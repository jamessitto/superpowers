# GUI, tray menu and cursor patterns

## GUI Patterns

### Tab Control Dashboard
```ahk
gui := Gui("+Resize +MinSize900x600", "Dashboard Title")
tabs := gui.Add("Tab3", "x10 y10 w800 h500", ["Tab1", "Tab2", "Tab3"])
tabs.UseTab(1)
; ... add controls for tab 1
tabs.UseTab(2)
; ... add controls for tab 2
tabs.UseTab()  ; Exit tab context
```

### ListView with Custom Sorting
```ahk
lv := gui.Add("ListView", "x20 y100 w760 h350", ["Col1", "Col2", "Col3"])
lv.OnNotify(-108, OnColumnClick)  ; LVN_COLUMNCLICK = -108

OnColumnClick(ctrl, lParam, *) {
    column := NumGet(lParam, 3 * A_PtrSize + 4, "Int") + 1
    ; Implement insertion sort on the data array, then repopulate the ListView
}
```

### ListView Direct Messages
```ahk
; Set column width: LVM_SETCOLUMNWIDTH = 0x101E
SendMessage(0x101E, columnIndex, width, lv.Hwnd)
; Get column width: LVM_GETCOLUMNWIDTH = 0x101D
width := SendMessage(0x101D, columnIndex, 0, lv.Hwnd)
; Set column order: LVM_SETCOLUMNORDERARRAY = 0x103A
; Get column order: LVM_GETCOLUMNORDERARRAY = 0x103B
; Get header control: LVM_GETHEADER = 0x101F
```

### Flicker-Free ListView Updates
```ahk
lv.Opt("-Redraw")   ; Freeze drawing
lv.Delete()         ; Clear all rows
; ... repopulate ...
lv.Opt("+Redraw")   ; Resume drawing
```

### Dark Mode / Task Manager Look (verified in CPU Profiler v2.5)
- Read `HKCU\...\Themes\Personalize\AppsUseLightTheme` (0 = dark). Dark title bar: `DwmSetWindowAttribute(hwnd, 20, 1)`.
  uxtheme ordinal #135 `SetPreferredAppMode(2)` + #136 gives dark scrollbars and menus (resolve them with `GetProcAddress(h, 135)`).
- Controls: `DarkMode_Explorer` for Button, UpDown and ListView. `DarkMode_CFD` + `Background` option for DDL and Edit.
- ListView header: `DarkMode_ItemsView` draws **dim text**. The ListView ignores its parent's reply to header
  NM_CUSTOMDRAW (OnMessage only ever sees the prepaint stage), so subclass the ListView
  (`SetWindowSubclass` + `CallbackCreate(fn, "F", 6)`) and `SetTextColor` in CDDS_ITEMPREPAINT.
- Cell colours: `lv.OnNotify(-12, fn)` works (even inside Tab3). Write both clrText and clrTextBk for every
  sub-item, because comctl32 carries them over. Colours are COLORREF (BGR).
- Pitfall: `IsInteger("272727")` is true, so parse hex colour strings with `Integer("0x" s)`.
- Tab3 strip can't be themed dark. Use a nav rail of Text controls, create the Tab3 with `Buttons -Theme`, and move it to
  `y = -stripHeight` (TCM_ADJUSTRECT) so it serves only as a page container.
- Graphs: draw into a compatible bitmap and assign it with STM_SETIMAGE to a `+0xE` static. Delete the returned old bitmap.
- **Stateful DLLs (pdh, etc.)**: DllCall unloads a DLL it loaded itself after each call, so handles die
  (PDH_INVALID_HANDLE 0xC0000BBC). `DllCall("LoadLibrary", "Str", "pdh.dll")` once at startup.
  System CPU like Task Manager = PDH `\Processor Information(_Total)\% Processor Utility` (cap at 100);
  never sum per-process WMI `PercentProcessorTime`.
- AHK names are case-insensitive: a local `format := (v) => ...` shadows `Format()` ("Too many parameters").
  Never name locals after built-ins (format, round, min, max, sort, type...).
- Tree-style ListView: state image list (LVM_SETIMAGELIST, LVSIL_STATE=2) with ▸/▾ chevrons, plus
  LVM_SETITEMW (LVIF_IMAGE|LVIF_STATE|LVIF_INDENT; iImage -2 = none). Toggle on NM_CLICK when LVM_HITTEST
  flags include LVHT_ONITEMSTATEICON (0x8). Icons: `IL_Add(il, exePath, 1)` cached per path.
- Protected processes (antivirus) have no WMI ExecutablePath: use OpenProcess(0x1000) + QueryFullProcessImageNameW,
  then the FileDescription for the Task Manager name.
- **Startup re-entrancy**: COM/WMI/PDH calls pump messages, so hotkeys/tray clicks can run handlers mid
  auto-execute. Use `Critical "On"` until state (history files) is loaded, and never rewrite a data file
  from an unloaded in-memory copy (guard flag + temp file + .bak). This wiped CPU Profiler history once.
- **Timer back-off after sleep**: a sample frozen by sleep reports hours of elapsed time. Cap any
  `elapsed`-based delay and handle WM_POWERBROADCAST resume (0x7/0x12).
- ListView small and state image lists must have the **same height**, or icons bleed into each other.
  For taller rows, build a row-height icon list (DrawIconEx centred + ImageList_AddMasked).
- Web lookups from AHK: `ComObject("Msxml2.XMLHTTP.6.0")` async + poll `readyState` (uses the system
  proxy). The WebSearch tool is VPC-SC blocked here, but file.net is reachable.
- Built-in ListView header sorting runs after your LVN_COLUMNCLICK handler. Use `NoSort` when you sort yourself.
- Under Git Bash double the slashes: `AutoHotkey64.exe //ErrorStdOut //validate <file>` (rc=0 valid, rc=2 + error text invalid).
  and `-RedirectStandardError` (exit 0 = loads).

### GUI Resize Handler
```ahk
gui.OnEvent("Size", ResizeHandler)
ResizeHandler(gui, minMax, width, height) {
    if (minMax == -1)  ; Minimized
        return
    ; Reposition and resize controls relative to width/height
}
```

### Draggable Splitter
Use a narrow Text control as a visual splitter, then handle WM_LBUTTONDOWN (0x201),
WM_MOUSEMOVE (0x200), and WM_LBUTTONUP (0x202) via OnMessage to adjust the split ratio.

### INI Settings Persistence
```ahk
; Save
IniWrite(value, settingsPath, "Section", "Key")
; Load with default
value := IniRead(settingsPath, "Section", "Key", defaultValue)
```

---

## Tray Menu Patterns

### Dynamic Menu with Submenus
```ahk
; Top-level items
A_TrayMenu.Add("Item Name", HandlerFunc)
A_TrayMenu.Add()  ; Separator

; Submenu
subMenu := Menu()
subMenu.Add("Sub Item", SubHandler)
A_TrayMenu.Add("Submenu Label", subMenu)

; Checkmarks
A_TrayMenu.Check("Item Name")
A_TrayMenu.Uncheck("Item Name")
```

### Dynamic Menu Rename (for showing current values)
```ahk
MenuUpdateValue(ItemName, ItemPos, MyMenu) {
    global CurrentValue, MenuStr
    ib := InputBox("Enter new value:", "Setup", "w300 h130", CurrentValue)
    if (ib.Result = "OK" && IsNumber(ib.Value)) {
        OldName := MenuStr
        CurrentValue := ib.Value
        MenuStr := "Setting (" CurrentValue ")"
        MyMenu.Rename(OldName, MenuStr)
    }
}
```

### Custom Tray Icon with Per-State Changes
```ahk
UpdateIcon(iconPath) {
    if FileExist(iconPath) {
        try TraySetIcon(iconPath)
        try {
            hIcon := LoadPicture(iconPath, "w32 h32", &imgType)
            oldDetect := A_DetectHiddenWindows
            DetectHiddenWindows(true)
            SendMessage(0x0080, 0, hIcon, , "ahk_id " A_ScriptHwnd)  ; WM_SETICON ICON_SMALL
            SendMessage(0x0080, 1, hIcon, , "ahk_id " A_ScriptHwnd)  ; WM_SETICON ICON_BIG
            DetectHiddenWindows(oldDetect)
        }
    }
}
```

### Tray Icon Click Handler (Left-Click Override)
```ahk
OnMessage(0x0404, TrayIconClick)
TrayIconClick(wParam, lParam, msg, hwnd) {
    if (lParam == 0x202)  ; WM_LBUTTONUP
        Run("ms-settings:network-wifi")
}
```

---

## Cursor Management

### Hide/Show System Cursors
```ahk
ToggleCursor(hide) {
    global CursorIsHidden
    if (hide) {
        if (CursorIsHidden)
            return
        AndMask := Buffer(128, 0xFF)
        XorMask := Buffer(128, 0)
        hCursor := DllCall("CreateCursor", "Ptr", 0, "Int", 0, "Int", 0,
            "Int", 32, "Int", 32, "Ptr", AndMask, "Ptr", XorMask, "Ptr")
        SystemCursors := [32512, 32513, 32514, 32515, 32516,
            32642, 32643, 32644, 32645, 32646, 32648, 32649, 32650]
        for id in SystemCursors {
            hCopy := DllCall("CopyImage", "Ptr", hCursor, "UInt", 2,
                "Int", 0, "Int", 0, "UInt", 0, "Ptr")
            DllCall("SetSystemCursor", "Ptr", hCopy, "UInt", id)
        }
        CursorIsHidden := true
    } else {
        if (!CursorIsHidden)
            return
        DllCall("SystemParametersInfo", "UInt", 0x0057, "UInt", 0, "Ptr", 0, "UInt", 0)
        CursorIsHidden := false
    }
}
```

---

