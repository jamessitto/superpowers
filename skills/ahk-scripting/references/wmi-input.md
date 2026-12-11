# WMI, performance counters and input validation patterns

## WMI Integration (CPU Profiler Patterns)

### Connect to WMI
```ahk
wmi := ComObjGet("winmgmts:")
```

### Process Enumeration
```ahk
for process in wmi.ExecQuery("Select ProcessId, Name, ExecutablePath, SessionId from Win32_Process") {
    pid := process.ProcessId ""
    exeName := process.Name ""
}
```

### Performance Counters
```ahk
query := "Select Name, IDProcess, PercentProcessorTime, IOReadBytesPersec, IOWriteBytesPersec, WorkingSetPrivate from Win32_PerfFormattedData_PerfProc_Process"
for proc in wmi.ExecQuery(query) {
    usage := Min(100, proc.PercentProcessorTime / LogicalProcessors)
}
```

### GPU Usage via Performance Counters
```ahk
query := "Select Name, UtilizationPercentage from Win32_PerfFormattedData_GPUPerformanceCounters_GPUEngine"
for engine in wmi.ExecQuery(query) {
    ; Parse PID from instance name: "pid_1234_..."
    if RegExMatch(engine.Name "", "i)(?:^|_)pid_(\d+)(?:_|$)", &pidMatch)
        pid := pidMatch[1]
}
```

### Process Classification (User vs System)
```ahk
IsKnownSystemProcess(exeName) {
    static systemNames := Map("dwm.exe", true, "winlogon.exe", true, "csrss.exe", true,
        "lsass.exe", true, "services.exe", true, "smss.exe", true, "svchost.exe", true,
        "sihost.exe", true, "fontdrvhost.exe", true, "wininit.exe", true)
    return systemNames.Has(StrLower(exeName))
}

; Also check: SessionId == 0 means system session, ProcessId == 4 is System
```

### File Version Info (Display Name)
Use `version\GetFileVersionInfoW` + `version\VerQueryValueW` to extract `FileDescription`
from an executable's version resource for human-friendly process names.

---

## Input Validation Patterns

### Ghost Mouse Movement Filtering
The Wake Manager distinguishes real user input from system-generated mouse events:

1. **Teleport detection**: Movement > 2000px requires simultaneous keyboard or click input
2. **Continuous movement verification**: Sample mouse position 10 times at 15ms intervals; need >= 2 frames with 0 < distance < 300px
3. **Zero-distance ghosts**: Ignore events where the mouse didn't actually move (caused by notifications, app simulations)
4. **Micro-drift**: Small movements without keyboard/click activity are ignored

### Hardware-in-Use Detection (Webcam/Microphone)
```ahk
IsHardwareInUse(hardwareType) {
    basePath := "HKCU\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\" hardwareType
    Loop Reg, basePath, "K" {
        try {
            if (RegRead(basePath "\" A_LoopRegName, "LastUsedTimeStop") == 0)
                return true  ; Device currently in use
        }
    }
    ; Also check NonPackaged subkey
    nonPackagedPath := basePath "\NonPackaged"
    Loop Reg, nonPackagedPath, "K" {
        try {
            if (RegRead(nonPackagedPath "\" A_LoopRegName, "LastUsedTimeStop") == 0)
                return true
        }
    }
    return false
}
; Usage: IsHardwareInUse("webcam"), IsHardwareInUse("microphone")
```

---

