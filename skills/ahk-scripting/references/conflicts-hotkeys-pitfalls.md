# Conflict analysis, hotkey registry, pitfalls and debugging

### 7. Conflict & Interference Analysis
Before writing or modifying any AHK script, you MUST perform a conflict check against all
running scripts in the codebase. Check for:

**Hotkey collisions**: Compare every hotkey (`^!key`, `#+key`, `~key`, `#HotIf` blocks) in
the new/modified script against the hotkey table below. Two scripts binding the same hotkey
causes undefined behavior — whichever loaded last wins, and the other silently fails.

**Timer interference**: Two scripts polling the same Windows subsystem at high frequency can
cause performance problems or race conditions. Known shared subsystems:
- Taskbar state (`Shell_TrayWnd`, `Shell_SecondaryTrayWnd`) — used by Taskbar Tweaks AND Fix Hidden Taskbar
- Power status (`GetSystemPowerStatus`) — used by Wake Manager AND CPU Profiler (indirectly via WMI)
- Window enumeration (`WinGetList`) — used by Fix Hidden Taskbar (every 250ms) AND CPU Profiler (every 30s)
- Mouse position (`MouseGetPos`) — used by Wake Manager (every 1s) AND Taskbar Tweaks (every 150ms)

**OnMessage conflicts**: Only one handler per message ID is effective per script, but two
scripts can each register their own handler for the same message. If both scripts need to
respond to `WM_POWERBROADCAST (0x0218)`, that's fine — they're separate processes. But within
a single script, a second `OnMessage` for the same ID replaces the first.

**Global resource conflicts**: Watch for scripts that both manipulate:
- System cursors (only Wake Manager should hide/restore cursors)
- Taskbar z-order (only Fix Hidden Taskbar should call `SetWindowPos` on taskbars)
- Window focus (`SetForegroundWindow`, `WinActivate`) — multiple scripts fighting over focus
  cause flickering
- Power plans (`powercfg /s`) — only Wake Manager should auto-switch plans

**If a conflict is found**: Report it explicitly before making changes. Propose one of:
- Adjusting the hotkey/timer to avoid the collision
- Adding a coordination mechanism (e.g., a shared flag file or window message)
- Merging the conflicting functionality into one script (see Merge/Split Guidance below)

## Hotkey Registry (Conflict Check Reference)

This is the authoritative table for Rule 7 (Conflict & Interference Analysis). Check every
new hotkey against this list before registering it.

### Global Hotkeys (Active System-Wide)

| Shortcut | Script | Action |
|----------|--------|--------|
| Ctrl+Alt+K | Wake Manager | Emergency kill switch (stop screensaver) |
| Ctrl+Alt+L | Wake Manager | Manual screensaver deploy |
| Ctrl+Alt+F | Taskbar Fix | Manual taskbar fullscreen fix |
| Ctrl+Alt+S | Taskbar Fix | Diagnose stuck taskbar |
| Ctrl+Alt+N | Taskbar Fix | Debug flicker log |
| Ctrl+Alt+G | Taskbar Fix | Hidden taskbar fallback fix |
| Ctrl+Alt+D | Taskbar Tweaks | Toggle debug mode |
| Ctrl+Alt+I | Taskbar Tweaks | Toggle inspector mode |
| Ctrl+Alt+P | CPU Profiler | Show/hide profiler dashboard |
| Shift+Esc | Taskbar Fix, CPU Profiler | Exit script |
| Shift+Win+Left/Right | Taskbar Fix | Smart cross-monitor window move |

### Context-Sensitive Hotkeys (#HotIf)

| Shortcut | Script | Context | Action |
|----------|--------|---------|--------|
| Esc (double) | Wake Manager | `#HotIf WasScreensaverActive` | Exit screensaver |
| Alt+Tab | Wake Manager | `#HotIf WasScreensaverActive` | Exit screensaver |
| Esc (double) | Taskbar Fix | Always (via `~Esc`) | Abort active fix loop |
| LButton | Taskbar Tweaks | `#HotIf IsTrayElement() && trayOpenTime < 1s` | Swallow accidental click |

### Passthrough Hooks (~ prefix, don't block the key)

| Shortcut | Script | Purpose |
|----------|--------|---------|
| ~LButton | Wake Manager | Track last physical click time |
| ~RButton | Wake Manager | Track last physical click time |
| ~MButton | Wake Manager | Track last physical click time |
| ~WheelUp | Wake Manager | Track last physical click time |
| ~WheelDown | Wake Manager | Track last physical click time |
| ~LButton | Taskbar Tweaks | Detect manual tray open |
| ~LWin | Taskbar Tweaks | Suppress native Start, inject vkE8 |
| ~RWin | Taskbar Tweaks | Suppress native Start, inject vkE8 |
| LWin Up | Taskbar Tweaks | Multi-monitor Start Menu override |
| RWin Up | Taskbar Tweaks | Multi-monitor Start Menu override |

### Available Ctrl+Alt Slots
These Ctrl+Alt+letter combos are NOT yet used:
`A B C E H J M O Q R T U V W X Y Z`

When adding a new hotkey, pick from this list and update this table.

---

## Common Pitfalls

1. **Buffer size for 64-bit**: Many Windows structs differ between 32-bit and 64-bit.
   Always use `A_PtrSize == 8 ? size64 : size32` for struct buffers.

2. **WinGetList returns stale handles**: Always wrap subsequent operations in Try blocks.

3. **Coordinate modes**: Set `CoordMode("Mouse", "Screen")` for multi-monitor work.
   Virtual desktop coordinates can be negative (monitors left of primary).

4. **DPI scaling**: Windows reports physical pixels after DPI awareness is set. Without it,
   coordinates are scaled and may not match actual screen positions.

5. **Timer re-entry**: If a timer callback takes longer than the interval, AHK queues the
   next invocation. Use a `global InProgress := false` flag to prevent re-entry for expensive
   operations (like WMI queries).

6. **WinExist("A") vs WinGetID("A")**: Both return the active window handle, but `WinExist`
   also sets the Last Found Window for subsequent commands.

7. **OnMessage callbacks**: The callback receives `(wParam, lParam, msg, hwnd)`. Return a
   value to prevent further processing of the message.

8. **Keep-Alive during screensaver**: Send a null keypress to prevent Windows from sleeping:
   `Send("{Blind}{vk07}")` (VK_UNDEFINED, no visible effect).

---

## Testing & Debugging

- Use `TrayTip("Title", "Message", "Iconi")` for non-intrusive notifications during development
- Use `ToolTip("debug info")` with `SetTimer((*) => ToolTip(), -2500)` for auto-clearing debug output
- The CPU Profiler's "AHK performance" tab lists all running AHK scripts with CPU/RAM usage per PID
- Log diagnostic events to timestamped files rather than using MsgBox (which blocks the script)
- Use `Ctrl+Alt+D` in Taskbar Tweaks to toggle debug mode showing window class/control info
- Use `Ctrl+Alt+I` in Taskbar Tweaks for inspector mode (shows class, title, control under cursor)

---

## Common pitfalls

- DropDownList/ComboBox option is `Choose1`, not `Choice1` (throws when the GUI opens).
- UpDown rejects `Step15` (Invalid option): use `Range` only.
- UpDown fires Change during creation, before dependent controls exist: guard the handler.
- `#Requires` and hotkey definitions must not be indented.
