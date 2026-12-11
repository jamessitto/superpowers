# Log Instrumentation (AHK / Python scripts)

Use when a script misbehaves, crashes, leaks memory, uses high RAM/CPU, gives false positives,
fails to sleep/wake/restore, or "doesn't work" and the cause isn't obvious from the code.
Never suggest fixes blind.

1. **Instrument** the suspect path: entry/exit, branch decisions, API return values
   (`DllCall` result + `A_LastError`), caught exceptions, all with timestamps.
   - AHK: `FileAppend(FormatTime(, "HH:mm:ss") " " msg "`n", A_ScriptDir "\debug.log")`
   - Python: `logging.basicConfig(filename=<script_dir>/debug.log, format="%(asctime)s %(levelname)s %(message)s", level=DEBUG)`
2. **Launch.** AHK: bump the version and reload only that script (see superpowers:ahk-scripting,
   never kill all AHK processes). Python: run with the project interpreter; servers with `run_in_background`.
3. **Trigger** the behaviour yourself (call the function, curl the endpoint, run the test entry point).
   If it needs the user, ask for one specific action.
4. **Read the log tail** (`tail -n 60`), never the whole file. Quote only the relevant lines.
5. **Fix, rerun, confirm** the log shows the expected path. Do not say "fixed" until the user-visible
   symptom is re-measured live for a realistic duration (leaks: memory over >= 10 min; hangs: run past
   the previous failure time; metrics: compare with the reference tool, e.g. Task Manager) and every
   running instance/window runs the new build. Then remove the logging or put it behind a debug flag,
   and tell the user which.
