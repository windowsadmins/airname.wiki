# Troubleshooting

AirName has no console and no UI for reporting problems, so the log is the
primary instrument. Start there for almost everything on this page.

## The log

| Order | Path |
|---|---|
| 1 | `%ProgramData%\ManagedUtilities\logs\airname.log` |
| 2 | `%LOCALAPPDATA%\AirName\logs\airname.log` |
| 3 | `%TEMP%\AirName\logs\airname.log` |

The first `INFO` line of every run states which one was chosen, so if you are
unsure, check both of the first two:

```powershell
Get-Content "$env:ProgramData\ManagedUtilities\logs\airname.log","$env:LOCALAPPDATA\AirName\logs\airname.log" -Tail 20 -ErrorAction SilentlyContinue
```

Watch it live while you reproduce a problem — the file is opened with
`FileShare.ReadWrite`, so this does not interfere with the running app:

```powershell
Get-Content "$env:ProgramData\ManagedUtilities\logs\airname.log" -Wait -Tail 5
```

Rolled generations are `airname.log.1` through `airname.log.5`, newest first.

### There is no verbosity switch

`FileLog.MinimumLevel` defaults to `Debug` and nothing changes it, so AirName
already logs everything it is capable of logging. There is no `-v` flag, no
environment variable and no registry value to raise verbosity. What you see is
what exists:

| Level | Emitted for |
|---|---|
| `INFO` | Start-up (version and log path), the resolved sharing name, a name change (old and new), exit |
| `WARN` | The registry read for `srvcomment` failed; the embedded tray icon was not found |
| `ERROR` | The embedded icon could not be loaded; any unhandled exception |
| `DEBUG` | The full text of an exception that produced an `ERROR` |

If a symptom produces no log line at all, that itself is diagnostic — see the
first entry below.

## No tray icon appears, and the log is empty

**Cause:** another instance already holds the global mutex. `Main()` returns
before the logger is touched, so a duplicate launch is completely silent.

**Check:**

```powershell
Get-Process airname -ErrorAction SilentlyContinue | Select-Object Id, SessionId, Path, StartTime
```

The mutex is `Global\`-scoped, so an instance in *another session* — a
disconnected RDP session, a fast-user-switched account, a leftover process from a
previous user — blocks the one you are launching now. On a multi-session machine
this is the usual explanation.

**Fix:** stop the stray process, then launch again.

```powershell
Stop-Process -Name airname -Force
```

If the log is empty and no `airname` process exists, the executable never
started at all — see "does not start at login" below.

## No tray icon, but the process is running and the log looks fine

**Cause:** the icon is in the notification-area overflow, or Explorer dropped it
during a restart.

**Check:** click the chevron next to the clock. Windows hides new tray icons by
default.

**Fix:** Settings → Personalisation → Taskbar → **Other system tray icons**, and
turn `airname` on. To make this the default across a fleet, this is a Windows
notification-area setting, not something AirName can influence.

If Explorer restarted while AirName was running, the icon can be lost — AirName
does not listen for the `TaskbarCreated` message. Restarting AirName restores it:

```powershell
Stop-Process -Name airname -Force
& 'C:\Program Files\AirName\airname.exe'
```

## A generic information icon instead of the AirName icon

**Cause:** the embedded `airname.ico` manifest resource could not be found or
could not be constructed into an `Icon`. `LoadEmbeddedIcon()` falls back to
`SystemIcons.Information`.

**Check the log** for one of:

```text
[2026-09-03 08:12:44] WARN  Embedded tray icon not found; using the system information icon
```

```text
[2026-09-03 08:12:44] ERROR Could not load the embedded tray icon; using the system information icon: ...
```

**Fix:** this indicates a broken build — the icon is embedded via an
`EmbeddedResource` item in `AirName.csproj` and should always be present.
Re-download the release artifact or rebuild. Cosmetic only; everything else works.

## The wrong name is displayed

The displayed string is `srvcomment` if it is a non-blank string, and the
computer name otherwise. Work through it in that order.

**Check what is actually stored:**

```powershell
Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters' -Name srvcomment -ErrorAction SilentlyContinue | Select-Object srvcomment
```

| Observation | Cause | Fix |
|---|---|---|
| The command returns nothing | `srvcomment` is not set | Set it — see [Configuration](Configuration) |
| It returns an empty or whitespace string | Blank values are rejected by `IsNullOrWhiteSpace`, so AirName uses the computer name | Set a real value |
| The value is correct but the label shows the old one | Not yet refreshed | Wait up to 5 minutes, lock and unlock the session, or restart the process |
| The value is correct but the label shows the hostname, and the log has a `WARN` about the registry | The read threw | Read the exception type in the `WARN` line; usually a permissions or hive problem |
| The value is stored as a `REG_DWORD` or other non-string type | Only `string` values are accepted | Recreate it as `REG_SZ` / `-Type String` |

**Confirm what AirName resolved**, which removes all guesswork:

```powershell
Select-String -Path "$env:ProgramData\ManagedUtilities\logs\airname.log" -Pattern 'Sharing name' | Select-Object -Last 5
```

A name change is logged with both values:

```text
[2026-09-03 09:41:12] INFO  Sharing name changed from "DESKTOP-A1B2C3" to "Lab A - Station 07"
```

If you see that line and the screen still shows the old string, the render did
not happen — restart the process.

**A note on `net config server`:** it writes the same value AirName reads, but
some management tooling also writes `srvcomment` during provisioning. If a name
keeps reverting, something else owns the value; the AirName log's "changed from
… to …" lines will show you when and to what.

## Does not start at login

AirName registers no autostart of its own. If it is not starting, the mechanism
you deployed is not firing.

**Startup-folder deployments** — verify the shortcut exists and that the user has
not disabled it:

```powershell
Test-Path "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp\AirName.lnk"
```

Task Manager → **Startup apps** lists machine-wide Startup-folder items, and any
user can toggle them off for their own profile. That toggle is stored per-user
and survives reimaging of nothing — it follows the profile. If users keep
disabling it, switch to a scheduled task; see [Deployment](Deployment).

**Scheduled-task deployments** — check registration, last run time and last
result:

```powershell
Get-ScheduledTask -TaskName 'AirName' | Get-ScheduledTaskInfo
```

| `LastTaskResult` | Meaning |
|---|---|
| `0` | Started cleanly, or exited immediately because another instance holds the mutex |
| `0x41303` | Task has never run — the trigger did not fire |
| `0x2` | File not found — check the `Execute` path and that the binary is really there |
| `0x1` | Generic failure; check the task history and the Task Scheduler operational log |

Note that `0` here does not prove the label appeared — an instance blocked by the
mutex also exits with 0. Cross-reference the AirName log.

**A common misconfiguration** is running the task as `SYSTEM` or with no
interactive user. Session 0 has no visible desktop, so the process starts, logs
its start-up lines, and displays nothing anywhere. Check the principal:

```powershell
(Get-ScheduledTask -TaskName 'AirName').Principal | Format-List UserId, GroupId, RunLevel, LogonType
```

It should be the `INTERACTIVE` group (`S-1-5-4`) or an interactive user, at
`Limited` run level.

**Architecture mismatch:** an arm64 machine given the x64 build runs it under
emulation, and an x64 machine given the arm64 build does not run it at all. The
task result will be a load failure and nothing will be logged. Check the file:

```powershell
Get-Item 'C:\Program Files\AirName\airname.exe' | Select-Object Length, LastWriteTime
```

## Does not appear on the secondary display

**This is by design and cannot be configured.** `RenderAndPosition()` positions
the label using `Screen.PrimaryScreen.WorkingArea`, and there is exactly one
label instance. There is no monitor enumeration in the source, no setting to
pick a display, and no per-monitor duplication.

**Workarounds:**

| Situation | Approach |
|---|---|
| The user works on a monitor that is not the primary | Make the monitor they use the primary display in Windows display settings |
| Both monitors need the name | Not possible with the current build; the tray tooltip remains available on the primary taskbar |
| The primary changed after a dock/undock | `DisplaySettingsChanged` fires and the label repositions itself to the new primary; if it did not, restart the process |

The label is also invisible while a fullscreen application owns the *primary*
screen, which is the intended behaviour — see [Usage](Usage).

## The label is not visible at all, but the tray icon is

Work through these in order.

**A fullscreen app is active.** The label hides itself when
`SHQueryUserNotificationState` reports busy, exclusive Direct3D, or presentation
mode, or when the foreground window covers the whole primary screen. Minimise
the fullscreen app; the label returns within 500 ms. Presentation mode in
particular can stay on after a presentation ends.

**The taskbar is on the left or right edge, or auto-hides.** The label is placed
at `WorkingArea.Bottom + (taskbarHeight - h) / 2`, where `taskbarHeight` is
inferred from `Bounds.Height - WorkingArea.Height`. With a side-docked taskbar
that difference is zero, so the code substitutes 48 px — the label is then drawn
in a 48 px band below the working area, which on a side-docked layout is
off-screen. Move the taskbar to the bottom.

**A kiosk or shell replacement is in use.** With a custom shell there may be no
taskbar strip at the bottom of the screen for the label to overlay, and the label
is drawn below the working area regardless.

**Another topmost overlay is winning.** AirName re-asserts topmost on every
foreground change and every 500 ms, but another application doing the same thing
more aggressively can sit above it. Two overlays fighting for the same z-order
slot will visibly flicker.

**The text colour matches the background.** AirName reads
`SystemUsesLightTheme` under `HKCU`, not `AppsUseLightTheme`. If a machine has a
light system theme with a dark taskbar applied by some other means, the label
draws near-black text on a dark taskbar and is effectively invisible. Check:

```powershell
Get-ItemProperty 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize' | Select-Object SystemUsesLightTheme, AppsUseLightTheme
```

Aligning `SystemUsesLightTheme` with the taskbar's actual appearance fixes it.

## The label looks blurry or the wrong size after a scaling change

The project sets no explicit `HighDpiMode` and ships no application manifest.
`DisplaySettingsChanged` triggers a re-measure and re-render, which normally
corrects the size, but there is no `WM_DPICHANGED` handling.

**Fix:** restart the process. Every measurement is taken fresh at start-up.

```powershell
Stop-Process -Name airname -Force
& 'C:\Program Files\AirName\airname.exe'
```

## The label sits in an odd vertical position

The taskbar height is inferred, not queried. If `Bounds.Height -
WorkingArea.Height` is under 30 px, a fixed 48 px is assumed. Causes of a wrong
inference:

- An auto-hiding taskbar, which leaves only a sliver of reserved space.
- A taskbar docked to a side edge.
- Another always-on-top app reserving screen space at the bottom, which inflates
  the apparent taskbar height.

A bottom-docked, non-auto-hiding taskbar gives the correct result. There is no
setting to nudge the offset.

## Nothing is written to the log at all

**Cause 1:** the process is not running, or exited on the mutex check. Covered
above.

**Cause 2:** you are reading the wrong file. A standard user on a machine where
`%ProgramData%\ManagedUtilities\logs` is not writable gets
`%LOCALAPPDATA%\AirName\logs\airname.log` instead. Check both.

**Cause 3:** the log itself cannot be written. `FileLog` swallows every write
failure by design — a log that cannot be written must never change the tool's
behaviour — so this fails completely silently. Test writability:

```powershell
Set-Content -Path "$env:ProgramData\ManagedUtilities\logs\writetest.txt" -Value 'test'
```

If that fails, the fallback path should have been used; if neither has content,
the process is not starting.

## The app crashed and showed a .NET error dialog

Unhandled exceptions on the UI thread are logged as `ERROR` with the exception
type and message, followed by a `DEBUG` line carrying the whole exception text
including the stack. AirName then re-creates the standard WinForms
`ThreadExceptionDialog`, so the user-visible behaviour is unchanged from a normal
WinForms app.

Collect the stack:

```powershell
Select-String -Path "$env:ProgramData\ManagedUtilities\logs\airname.log" -Pattern 'Unhandled exception' -Context 0,20
```

Exceptions on non-UI threads go through `AppDomain.UnhandledException`, are
logged the same way, and then terminate the process as the CLR normally would.

## GDI handle growth

`RenderAndPosition()` allocates a screen DC, a memory DC and an `HBITMAP` on
every render, and frees all three in a `finally` block. Renders happen on
start-up, on a name change, on a display-settings change and on a general
user-preference change — not on the 500 ms timer, which only calls
`SetWindowPos`. Handle count should be flat over a long session.

If you are investigating a suspected leak:

```powershell
Get-Process airname | Select-Object Handles, @{n='GDI';e={$_.HandleCount}}, WorkingSet64
```

Sustained growth over hours on an idle machine would be a bug worth reporting
with the log attached.

## Reporting a problem

Open an issue at
[windowsadmins/airname/issues](https://github.com/windowsadmins/airname/issues)
with:

- Windows edition and build (`winver`), and the machine architecture.
- The version line from the top of the log.
- The relevant log excerpt.
- The value of `srvcomment` and of `SystemUsesLightTheme`.
- The autostart mechanism you deployed.

Redact machine names and any identifying strings before posting — the repository
is public.
