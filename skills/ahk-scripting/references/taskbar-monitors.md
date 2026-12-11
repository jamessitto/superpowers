# Taskbar, shell, multi-monitor, DPI and taskbar fix strategy

## Taskbar & Shell Patterns

### AppBar API
```ahk
; Check if taskbar is set to auto-hide
abd := Buffer(A_PtrSize == 8 ? 48 : 36, 0)
NumPut("UInt", abd.Size, abd, 0)
isAutoHide := DllCall("Shell32\SHAppBarMessage", "UInt", 4, "Ptr", abd) & 0x1

; Send ABM_ACTIVATE to refresh taskbar state
DllCall("Shell32\SHAppBarMessage", "UInt", 6, "Ptr", abd)
```

### Enforce Taskbar Topmost
```ahk
EnforceTaskbarsTopmost() {
    if WinExist("ahk_class Shell_TrayWnd")
        DllCall("User32\SetWindowPos", "Ptr", WinExist("ahk_class Shell_TrayWnd"),
            "Ptr", -1, "Int", 0, "Int", 0, "Int", 0, "Int", 0, "UInt", 0x0053)
    for hwnd in WinGetList("ahk_class Shell_SecondaryTrayWnd")
        Try DllCall("User32\SetWindowPos", "Ptr", hwnd,
            "Ptr", -1, "Int", 0, "Int", 0, "Int", 0, "Int", 0, "UInt", 0x0053)
}
```

### SetWindowPos Flags
```
HWND_TOPMOST    = -1
HWND_NOTOPMOST  = -2
HWND_BOTTOM     = 1
SWP_NOSIZE      = 0x0001
SWP_NOMOVE      = 0x0002
SWP_NOACTIVATE  = 0x0010
SWP_NOZORDER    = 0x0004
SWP_FRAMECHANGED = 0x0020
0x0013 = SWP_NOSIZE | SWP_NOMOVE | SWP_NOACTIVATE
0x0037 = SWP_NOSIZE | SWP_NOMOVE | SWP_NOZORDER | SWP_NOACTIVATE | SWP_FRAMECHANGED
0x0053 = SWP_NOSIZE | SWP_NOMOVE | SWP_NOACTIVATE | SWP_NOZORDER | SWP_FRAMECHANGED (custom combo)
```

### Window Class Reference
```
Shell_TrayWnd            = Primary taskbar
Shell_SecondaryTrayWnd   = Secondary monitor taskbars
WorkerW / Progman        = Desktop
NotifyIconOverflowWindow = Tray overflow popup
StartMenuExperienceHost  = Start menu (Win11)
SearchHost               = Search bar
Xaml_WindowedPopupClass  = UWP popups
Windows.UI.Core.CoreWindow = UWP core windows
Chrome_WidgetWin_1       = Chromium-based apps (Chrome, Edge, VS Code, Electron)
SIBTranslucentLayer      = StartIsBack/Start11 taskbar skin
EdgeUiInputWndClass      = Edge gesture input area
Button                   = Start button (standalone hidden window)
```

### Focus Steal Prevention & Recovery
```ahk
SafeRestoreFocus(targetHwnd) {
    if (!targetHwnd || !WinExist(targetHwnd))
        return "N/A"
    curThread := DllCall("Kernel32\GetCurrentThreadId", "UInt")
    foreThread := DllCall("User32\GetWindowThreadProcessId",
        "Ptr", DllCall("User32\GetForegroundWindow", "Ptr"), "Ptr", 0, "UInt")
    DllCall("User32\AttachThreadInput", "UInt", curThread, "UInt", foreThread, "Int", 1)
    WinActivate(targetHwnd)
    DllCall("User32\SetForegroundWindow", "Ptr", targetHwnd)
    DllCall("User32\AttachThreadInput", "UInt", curThread, "UInt", foreThread, "Int", 0)
}
```

### Flash State Clearing (Unstick Taskbar Buttons)
```ahk
ClearFlashState(hwnd) {
    cbSize := (A_PtrSize == 8) ? 32 : 20
    fwi := Buffer(cbSize, 0)
    NumPut("UInt", cbSize, fwi, 0)
    NumPut("Ptr", hwnd, fwi, A_PtrSize == 8 ? 8 : 4)
    NumPut("UInt", 0, fwi, A_PtrSize == 8 ? 16 : 8)   ; FLASHW_STOP
    DllCall("User32\FlashWindowEx", "Ptr", fwi)
}
```

---

## Multi-Monitor & DPI Patterns

### Monitor Detection
```ahk
GetMonitorFromPoint(X, Y) {
    Loop MonitorGetCount() {
        MonitorGet(A_Index, &L, &T, &R, &B)
        if (X >= L && X <= R && Y >= T && Y <= B)
            return A_Index
    }
    return 0
}

GetMonitorFromWindow(hwnd) {
    Try {
        WinGetPos(&wX, &wY, &wW, &wH, hwnd)
        midX := wX + (wW // 2)
        midY := wY + (wH // 2)
        Loop MonitorGetCount() {
            MonitorGet(A_Index, &L, &T, &R, &B)
            if (midX >= L && midX < R && midY >= T && midY < B)
                return A_Index
        }
    }
    ; Fallback to OS MonitorFromWindow
    hMon := DllCall("User32\MonitorFromWindow", "Ptr", hwnd, "UInt", 2, "Ptr")
    if (hMon) {
        Loop MonitorGetCount() {
            MonitorGet(A_Index, &L, &T, &R, &B)
            rect := Buffer(16)
            NumPut("Int", L, "Int", T, "Int", R, "Int", B, rect)
            hMonAHK := DllCall("User32\MonitorFromRect", "Ptr", rect, "UInt", 2, "Ptr")
            if (hMon == hMonAHK)
                return A_Index
        }
    }
    return 0
}
```

### Per-Monitor DPI
```ahk
GetMonitorDPI(monitorIndex) {
    MonitorGet(monitorIndex, &L, &T, &R, &B)
    rect := Buffer(16)
    NumPut("Int", L, "Int", T, "Int", R, "Int", B, rect)
    hMon := DllCall("User32\MonitorFromRect", "Ptr", rect, "UInt", 2, "Ptr")
    if (hMon) {
        dpiX := 0, dpiY := 0
        if !DllCall("Shcore\GetDpiForMonitor", "Ptr", hMon, "Int", 0, "UInt*", &dpiX, "UInt*", &dpiY)
            return dpiX
    }
    return 96  ; Default DPI
}
```

### Cross-Monitor Window Move
When moving windows between monitors with different DPIs:
- Save window state per-monitor in a Map keyed by `hwnd -> monitorIndex -> {X,Y,W,H,Max}`
- When moving to a larger-resolution monitor from maximized, restore to proportional size instead of re-maximizing
- Clamp window position to target monitor work area
- Calculate center position as percentage of source monitor, apply same percentage to target

---

## Taskbar Fix Strategy (Escalation Ladder)

When the taskbar is hidden behind another window, the Fix script tries these in order:

1. **HWND_TOPMOST elevation** - Set taskbar z-order to topmost
2. **AppBar activation** - Send ABM_ACTIVATE to the shell
3. **Fullscreen window trim** - Shrink borderless fullscreen windows by 2px to expose the taskbar edge
4. **VS Code style culprit detection** - Detect Chrome_WidgetWin_1 windows missing WS_CLIPCHILDREN (style signature 0x15c70000); minimize to release the taskbar
5. **Silent frame redraw** - Toggle WS_CAPTION style + SetWindowPos with SWP_FRAMECHANGED to force window edge recalculation
6. **Window edge nudge** - Shrink window by 1px, sleep, restore size, then demote z-order to HWND_BOTTOM
7. **Double-F11 reset** - Send F11 twice (enter/exit fullscreen) on Chromium windows
8. **Phantom menu collapse** - Send WM_CANCELMODE to shell popup classes that may hold taskbar attention
9. **Flash state clearing** - Broadcast FLASHW_STOP to all background windows
10. **Brute-force minimize diagnostic** - Minimize windows one by one to identify the culprit

For stuck taskbar (visible when it should auto-hide), the order is:
1. Phantom menu collapse
2. Flash state broadcast
3. Desktop focus reset (activate Progman, then restore)
4. ABM_ACTIVATE refresh
5. Chromium minimize-restore cycle

---

