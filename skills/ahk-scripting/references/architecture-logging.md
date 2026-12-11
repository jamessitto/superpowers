# AHK architecture patterns, logging and localization

## Architecture Patterns

### Script Header Template
```ahk
/* ==============================================================================
    SCRIPT NAME vX.Y
    Brief description of purpose
============================================================================== */

#Requires AutoHotkey v2.0
#SingleInstance Force

; DPI Awareness (choose the appropriate level)
Try DllCall("SetThreadDpiAwarenessContext", "ptr", -4)  ; Per-Monitor V2
Catch {
    Try DllCall("SetProcessDpiAwareness", "Int", 2)     ; Per-Monitor V1 fallback
}

CoordMode("Mouse", "Screen")

TrayTip("Script Name vX.Y", "Active.", "Iconi")

OnExit(ScriptExitHandler)
OnError(ScriptErrorHandler)
```

### Exit & Error Handlers
Every script logs its exit reason and unhandled errors to a file:
```ahk
ScriptExitHandler(ExitReason, ExitCode) {
    try {
        logDir := A_MyDocuments "\AutoHotkey\ScriptName"
        if !DirExist(logDir)
            DirCreate(logDir)
        logPath := logDir "\ExitLog.txt"
        logText := FormatTime(A_Now, "yyyy-MM-dd HH:mm:ss")
        logText .= " | EXIT | Reason: " ExitReason " | Code: " ExitCode "`n"
        FileAppend(logText, logPath)
    }
}

ScriptErrorHandler(thrown, mode) {
    try {
        logPath := A_ScriptDir "\ErrorLog.txt"
        errText := FormatTime(A_Now, "yyyy-MM-dd HH:mm:ss")
        errText .= " | ERROR | " thrown.Message " | Line: " thrown.Line "`n"
        FileAppend(errText, logPath)
    }
    return true  ; Suppress the default error dialog
}
```

### Timer-Based Architecture
Use `SetTimer` for periodic checks, not infinite loops. Patterns:
```ahk
SetTimer(MonitorFunction, 1000)    ; Recurring every 1 second
SetTimer(OneTimeCheck, -1)         ; Run once immediately
SetTimer(StopThisTimer, 0)         ; Disable a timer
```

### Cooldown & Debounce Patterns
```ahk
global Cooldowns := Map()

CheckWithCooldown(key, cooldownMs) {
    if (Cooldowns.Has(key) && A_TickCount - Cooldowns[key] < cooldownMs)
        return false  ; Still cooling down
    Cooldowns[key] := A_TickCount
    return true
}
```

### Double-Press Detection
```ahk
global LastPressTime := 0
~Esc:: {
    global LastPressTime
    now := A_TickCount
    if ((now - LastPressTime) < 400) {
        ; Double-press action
        LastPressTime := 0
        return
    }
    LastPressTime := now
}
```

---

## Logging Patterns

### Rolling Log (Time-Limited Retention)
The Wake Manager keeps only the last 48 hours of logs by parsing timestamps from existing
entries and discarding older ones on each write.

### Structured Session Log
The Taskbar Tweaks scripts log structured diagnostic sessions with:
- Timestamp, monitor index, issue type, outcome
- Pre-check diagnostics
- Per-window modification history with before/after positions
- Focus restoration status

### TSV Append + Periodic Rewrite
The CPU Profiler appends each sample as TSV to a history file, then periodically rewrites
the entire file to prune entries older than 7 days and compact hourly buckets.

### Log Cleanup Pattern
```ahk
CleanOldLogs(filePath) {
    ; Parse log blocks by separator, check timestamps, keep only recent entries
    ; The Taskbar scripts keep 2 hours; the Wake Manager keeps 48 hours
}
```

---

## Localization Awareness

The user's Windows installation uses French locale. Account for:
- Start button title: `"Start"` OR `"Démarrer"`
- Wi-Fi interface fields: `Profile` OR `Profil`, `Receive` OR `Réception`, `Rate` OR `Vitesse`
- Use `RegExMatch` with alternation for locale-independent parsing:
```ahk
if RegExMatch(output, "i)\b(?:Profile|Profil)\s*:\s*([^\r\n]+)", &m)
    ssid := Trim(m[1])
```

---

