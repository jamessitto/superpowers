# Windows API, DllCall, GUID, power management, process launch

## Windows API Patterns

### DllCall Convention
Always specify return types. Use `"Ptr"` for handles, `"Int"` for BOOL, `"UInt"` for DWORD:
```ahk
; SetWindowPos
DllCall("User32\SetWindowPos", "Ptr", hwnd, "Ptr", insertAfter,
    "Int", x, "Int", y, "Int", w, "Int", h, "UInt", flags, "Int")

; WindowFromPoint (Int64 packing for POINT struct)
pt := (targetY << 32) | (targetX & 0xFFFFFFFF)
hwnd := DllCall("User32\WindowFromPoint", "Int64", pt, "Ptr")

; GetAncestor (get root owner window)
rootHwnd := DllCall("User32\GetAncestor", "Ptr", hwnd, "UInt", 2, "Ptr")
```

### Buffer Patterns
```ahk
; SYSTEM_POWER_STATUS (12 bytes)
status := Buffer(12, 0)
DllCall("kernel32\GetSystemPowerStatus", "Ptr", status)
ACLine := NumGet(status, 0, "UChar")        ; 0=Battery, 1=AC
BatteryPct := NumGet(status, 2, "UChar")    ; 0-100 or 255=unknown
BatteryTime := NumGet(status, 4, "UInt")    ; Seconds remaining

; MEMORYSTATUSEX (64 bytes)
memStatus := Buffer(64, 0)
NumPut("UInt", 64, memStatus, 0)
DllCall("Kernel32\GlobalMemoryStatusEx", "Ptr", memStatus.Ptr, "Int")
memoryLoad := NumGet(memStatus, 4, "UInt")  ; % used
```

### GUID Operations
```ahk
; Parse a GUID from a pointer
guidBuf := Buffer(78)
DllCall("ole32\StringFromGUID2", "Ptr", guidPtr, "Ptr", guidBuf, "Int", 39)
guidStr := StrLower(SubStr(StrGet(guidBuf, "UTF-16"), 2, 36))

; Create a GUID buffer from string
guidBuffer := Buffer(16, 0)
DllCall("ole32\CLSIDFromString", "WStr", "{BA3E0F4D-B817-4094-A2D1-D56379E6A0F3}", "Ptr", guidBuffer)
```

### Power Plan Management
```ahk
GetActivePowerPlan() {
    activePtr := 0
    DllCall("powrprof\PowerGetActiveScheme", "Ptr", 0, "Ptr*", &activePtr)
    if (activePtr) {
        varGUID := Buffer(78)
        DllCall("ole32\StringFromGUID2", "Ptr", activePtr, "Ptr", varGUID, "Int", 39)
        guid := StrGet(varGUID, "UTF-16")
        DllCall("kernel32\LocalFree", "Ptr", activePtr)
        return StrLower(SubStr(guid, 2, 36))
    }
    return ""
}

SetPowerPlan(guid) {
    RunWait("powercfg /s " guid,, "Hide")
}
```

### Known Power Plan GUIDs
```
Balanced:         381b4222-f694-41f0-9685-ff5bb260df2e
High Performance: 5631cfe0-cb9f-40c8-94d9-a9469f49f0b3
Power Saver:      bcf6186b-4c3a-45b1-9199-efd0b92db5e1
```

### Power Event Registration
```ahk
; Register for lid open/close notifications
LidGUID := Buffer(16, 0)
DllCall("ole32\CLSIDFromString", "WStr", "{BA3E0F4D-B817-4094-A2D1-D56379E6A0F3}", "Ptr", LidGUID)
hNotify := DllCall("User32\RegisterPowerSettingNotification",
    "Ptr", A_ScriptHwnd, "Ptr", LidGUID, "UInt", 0, "Ptr")
OnMessage(0x0218, OnPowerBroadcast)  ; WM_POWERBROADCAST

; In cleanup:
DllCall("User32\UnregisterPowerSettingNotification", "Ptr", hNotify)
```

### WM_POWERBROADCAST wParam Values
```
0x0007 = PBT_APMRESUMESUSPEND (system woke from sleep)
0x0012 = PBT_APMRESUMEAUTOMATIC (automatic resume)
0x000A = PBT_APMPOWERSTATUSCHANGE (AC/battery changed)
0x8013 = PBT_POWERSETTINGCHANGE (lid open/close, etc.)
```

### System Sleep
```ahk
DllCall("PowrProf\SetSuspendState", "Int", 0, "Int", 0, "Int", 0)
```

---

## Wi-Fi Status via netsh

```ahk
RunWait(A_ComSpec ' /c chcp 65001 >nul & netsh wlan show interfaces > "' tempFile '"', , "Hide")
output := FileRead(tempFile, "UTF-8")
; Parse SSID, signal strength, speed with locale-aware regex
```

Note: VPNs can mask the raw SSID but often leave the Profile field intact. The script falls
back through Profile -> SSID -> "Secured VPN Network" -> "Disconnected".

---

## Process Launch Patterns

### Running AHK Scripts
```ahk
; Launch with the v2 interpreter
Run('"' EnvGet("LOCALAPPDATA") '\Programs\AutoHotkey\v2\AutoHotkey64.exe" "' scriptPath '"')
```

### Opening Windows Settings
```ahk
Run("ms-settings:batterysaver")
Run("ms-availablenetworks:")
```

### Hidden Command Execution
```ahk
RunWait("powercfg /s " guid,, "Hide")
```

---

