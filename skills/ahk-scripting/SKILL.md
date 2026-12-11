---
name: ahk-scripting
description: >
  Write, debug, and maintain AutoHotkey v2 scripts for Windows system automation.
  Covers Windows API integration, GUI dashboards, multi-monitor awareness, power management,
  taskbar manipulation, process monitoring, and all patterns established in the user's AHK codebase.
  Use before editing any .ahk file or when the user mentions SWPM, Smart Wake & Power Manager, Taskbar Manager/Tweaks, Window Manager, Excel Session Manager, Performance Manager, hybrid screensaver, or AutoHotkey.
version: 1.0.0
author: custom
category: automation
tags:
  - autohotkey
  - ahk-v2
  - windows-api
  - system-automation
  - gui
  - taskbar
  - power-management
---

# AutoHotkey v2 Scripting Skill

Use this skill when asked to write, modify, debug, or extend AutoHotkey scripts. This skill encodes
all conventions, patterns, and hard-won lessons from the user's production AHK codebase.

## Codebase Inventory

The user maintains these AHK scripts in `%USERPROFILE%\Documents\AutoHotkey\` (`A_MyDocuments "\AutoHotkey"`):

| Script | Location | Purpose |
|--------|----------|---------|
| Smart Wake & Power Manager v2.9.1 | `Smart Wake & Power Manager\Smart Wake & Power Manager.ahk` | Hybrid screensaver, power plan switching, battery automation, lid detection, wake logging |
| Taskbar Tweaks v1.35 | `Taskbar Tweaks\Taskbar tweaks.ahk` | Tray hover auto-open, Wi-Fi status icon, Start Menu multi-monitor override, Checker Plus auto-close |
| CPU Profiler v2.8 | `Smart Wake & Power Manager\CPU Profiler.ahk` | Task Manager style dashboard (nav rail, heat-map lists, GDI graphs, follows light/dark), CPU/GPU/RAM/Disk monitoring, process classification, history, threshold alerts |
| Fix Hidden Taskbar v3.47 | `Taskbar Tweaks\Fix hidden taskbar.ahk` | Proactive taskbar monitor, hidden/stuck taskbar repair, smart cross-monitor window move |

All scripts run simultaneously. They share the AutoHotkey64.exe interpreter.

SWPM runs via `Smart Wake & Power Manager\Smart Wake & Power Manager.exe`: NOT a compiled build, but a renamed copy of AutoHotkey64.exe (so SWPM gets its own process). It auto-loads the same-named `.ahk` beside it, so editing the `.ahk` is correct; no compile step.

---

## Mandatory Rules

### 1. AHK v2 Only
Every script MUST begin with `#Requires AutoHotkey v2.0`. Use v2 syntax exclusively:
- `variable := value` (not `variable = value`)
- `MyFunc()` (not `MyFunc:` labels)
- `Map()` (not associative arrays with `{}`)
- `Buffer()` (not `VarSetCapacity`)
- Fat-arrow functions where appropriate
- `Try { } Catch as err { }` (not `Try/Catch, e`)

### 2. Never Kill All AHK Instances
When reloading or restarting a script, NEVER use `taskkill /IM AutoHotkey64.exe`. This kills ALL
running AHK scripts. Instead:
- Use the script's own `Reload` command
- SWPM: reload by relaunching `Smart Wake & Power Manager\Smart Wake & Power Manager.exe` (not the `.ahk`); `#SingleInstance Force` replaces the running instance
- Find the specific PID via `WinGetPID` on the script's hidden window
- Use `ProcessClose(specificPID)` to target only one script
- The CPU Profiler's AHK tab shows all running scripts with their PIDs

### 3. #SingleInstance Force
Always include `#SingleInstance Force` to prevent duplicate instances of the same script.

### 4. Error Resilience
Wrap ALL window operations in `Try/Catch` or `Try` blocks. Windows can disappear between
the moment you enumerate them and the moment you act on them:
```ahk
Try {
    title := WinGetTitle(hwnd)
    class := WinGetClass(hwnd)
    WinGetPos(&x, &y, &w, &h, hwnd)
} Catch {
    continue  ; Window disappeared
}
```

### 5. OnExit Cleanup
Register `OnExit(CleanUpHandler)` to release system resources (power notifications, cursors,
DLL handles) when the script exits.

### 6. Mandatory Versioning
Every script MUST declare its version in its header comment block AND in a global variable.
Bump the version on every change — even single-line fixes.

**Version format**: `Major.Minor` (e.g., `v2.9`, `v3.47`). Increment:
- **Minor** for bug fixes, tweaks, parameter changes, new menu items
- **Major** for new subsystems, architectural changes, new script files, script splits/merges

**Required version locations** (both must be updated together):
1. The header comment block at the top of the file (human-readable)
2. A `TrayTip` or `A_IconTip` string that shows the version at startup or on hover

**Before editing any script**, read its current version. After editing, bump the version in
both locations and note the change in your response to the user.

**Why**: Multiple scripts run simultaneously and share hotkeys, timers, window classes, and
system hooks. A version mismatch between a running instance and the file on disk is a common
source of confusion when debugging. The version in the tray tooltip lets the user confirm
which version is actually loaded in memory.

### 7. Conflict & Interference Analysis
Before adding or changing a hotkey, timer, hook or system tweak, check it against the other running scripts: load `references/conflicts-hotkeys-pitfalls.md`.

### 8. Merge / Split Guidance
When adding new functionality, evaluate whether it belongs in an existing script or a new one.

**Propose MERGING into an existing script when**:
- The new feature shares the same system hooks or event sources (e.g., power events, taskbar
  monitoring, mouse tracking) as an existing script
- It would duplicate infrastructure already present in an existing script (WMI connection,
  tray menu, GUI, timer loop, logging)
- It needs to coordinate tightly with existing logic (e.g., a new battery rule belongs in
  Wake Manager, not a standalone script)
- The target script is under ~800 lines and the addition is under ~200 lines

**Propose SPLITTING from an existing script when**:
- A script exceeds ~1500 lines and contains clearly separable subsystems (this is why the
  CPU Profiler was split out of Taskbar Tweaks — it had grown too large)
- A subsystem has its own GUI, its own timer loop, and its own data files — signs it's an
  independent concern
- A crash in one subsystem would take down unrelated functionality (e.g., a WMI query
  timeout shouldn't kill the taskbar fix loop)
- The subsystem has a different polling interval or resource profile (e.g., a 30-second WMI
  query cycle shouldn't share a process with a 150ms mouse hover check)

**When splitting**:
- The new script gets its own version number starting at v1.0
- Update the old script's version (major bump) and its header comment to note what was removed
- Both scripts' header comments should cross-reference each other
- Move related data files (`.ini`, `.tsv`, log files) to the new script's directory
- Update the Codebase Inventory table in this skill

**When merging**:
- Bump the target script's version (minor if small addition, major if significant)
- Remove the source script file and update the Codebase Inventory
- Consolidate duplicate infrastructure (don't keep two WMI connections, two tray menus, etc.)

**Always state your recommendation** ("This belongs in Wake Manager because it shares the
power event hook" or "This should be a new script because it has its own GUI and 30-second
polling loop") and wait for the user to confirm before proceeding.

---


---

## Reference Index

Load the matching file (under `references/`) on demand; Read it with offset/limit or Grep.

| Topic | File | Load when |
|-------|------|-----------|
| Rule 7 conflict analysis, hotkey registry, pitfalls, testing | `references/conflicts-hotkeys-pitfalls.md` | Adding/changing a hotkey, timer, hook or tool that could interfere with other scripts; debugging odd behaviour |
| Script header, exit/error handlers, timers, debounce, logging, localization | `references/architecture-logging.md` | Creating a script or adding timers, cooldowns, double-press, logs, locale-dependent code |
| DllCall, buffers, GUIDs, power plans/events, sleep, Wi-Fi netsh, process launch | `references/windows-api-power.md` | Any DllCall/struct work, power management, launching programs or settings |
| AppBar, taskbar, SetWindowPos, window classes, focus/flash, monitors, DPI, fix ladder | `references/taskbar-monitors.md` | Taskbar/shell work, multi-monitor or DPI math, moving windows between monitors |
| Tab/ListView/dark-mode GUI, resize, INI, tray menus/icons, cursors | `references/gui-tray-cursor.md` | Building or editing GUIs, tray menus/icons, hiding system cursors |
| WMI, perf counters, GPU, process classification, ghost-mouse, webcam/mic detection | `references/wmi-input.md` | CPU Profiler work, process/perf monitoring, input-idle or hardware-in-use detection |
