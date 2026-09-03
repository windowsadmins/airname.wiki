# Usage

AirName is GUI-only. It has no console, no subcommands and no flags — `Main()`
takes no arguments, so the command line is `airname.exe` and nothing else.
Everything below describes the two surfaces it presents once running.

## Launching

```powershell
& 'C:\Program Files\AirName\airname.exe'
```

The process starts, acquires a global mutex, creates the tray icon and the
floating label, and enters the WinForms message loop via
`Application.Run(new AirNameContext())`. It runs until killed or until the
session ends.

Launching a second copy is harmless. The mutex
`Global\AirName-{7A3F2E1B-4C5D-6E7F-8A9B-0C1D2E3F4A5B}` is checked first; if it
already exists, `Main()` returns immediately — before any logging, before any
window is created. The second process exits silently with code 0 and leaves no
trace in the log. The mutex is in the `Global\` namespace, so this is one
instance per **machine**, not per session.

## The floating label

| Property | Behaviour |
|---|---|
| Content | The resolved sharing name, full length, no truncation |
| Position | Bottom-left of the primary display, `WorkingArea.Left + 4` horizontally, vertically centred in the taskbar strip |
| Background | None — per-pixel alpha, so only the glyphs and their shadow are opaque |
| Font | `Segoe UI Variable Display` 13 pt Bold, falling back to `Segoe UI` 13 pt Bold |
| Colour | Near-opaque white on dark themes, near-opaque black on light themes, with a 1 px contrasting drop shadow |
| Mouse | Completely inert — `WS_EX_TRANSPARENT` plus `HTTRANSPARENT` returned from `WM_NCHITTEST` |
| Taskbar entry | None — `ShowInTaskbar = false`, `WS_EX_TOOLWINDOW` |
| Focus | Never takes it — `WS_EX_NOACTIVATE` and `ShowWithoutActivation` |
| Z-order | Topmost, re-asserted on every foreground change and every 500 ms |

Because the label is click-through, clicks land on whatever is underneath —
usually the taskbar. Users can drag the taskbar, click Start, and pin apps with
the label sitting on top of them; there is nothing to move out of the way.

There is no way to move, resize, restyle or dismiss the label at runtime.

### Fullscreen behaviour

The label hides itself while a fullscreen application owns the screen and comes
back when it exits. This is checked on the same 500 ms timer and on every
foreground-window change, in `IsFullscreenAppActive()`:

1. `SHQueryUserNotificationState` is called. A result of `QUNS_BUSY` (2, an
   F11-style fullscreen window), `QUNS_RUNNING_D3D_FULL_SCREEN` (3, exclusive
   Direct3D), or `QUNS_PRESENTATION_MODE` (4) counts as fullscreen.
2. Otherwise the foreground window's rectangle is compared with the primary
   screen's bounds. A window covering the whole screen counts as fullscreen.
3. Step 2 explicitly excludes the shell's own windows by class name —
   `Progman`, `WorkerW`, `Shell_TrayWnd` and `Shell_SecondaryTrayWnd` — because
   the desktop and the taskbar span the screen without being fullscreen apps.

In practice this means the label disappears during a full-screen video, a game,
a PowerPoint slideshow, or a full-screen browser presentation, and reappears
within half a second of leaving it.

Note that both the geometry check and the label's own position use
`Screen.PrimaryScreen`. A fullscreen app on a secondary monitor does not hide
the label — correctly, since the label is on the primary display anyway.

## The tray icon

| Element | Behaviour |
|---|---|
| Icon | `assets/airname.ico`, embedded in the assembly and loaded from its manifest resources |
| Icon fallback | `SystemIcons.Information` if the embedded resource cannot be found or loaded; a `WARN` or `ERROR` is logged |
| Tooltip | The resolved name, truncated to 127 characters |
| Left click | Nothing — no `Click` or `DoubleClick` handler is registered |
| Right click | Opens the context menu |
| Balloon notifications | None |

### Context menu

The menu is rebuilt from scratch on every refresh, so it always shows the
current name. It has exactly three entries:

| Item | State | Action |
|---|---|---|
| *(the sharing name)* | Bold, disabled | Header only. Disabled deliberately, so it reads as a label rather than a command |
| — | Separator | |
| **Copy Name** | Enabled | `Clipboard.SetText(name)` — puts the displayed name on the clipboard |

**Copy Name** is the one interactive feature in the whole application. It exists
so a user on the phone with a help desk can paste the machine's name into a
ticket or a chat rather than reading it out.

### There is no Quit item

This is intentional for shared-device deployments — a user standing at a lab
machine should not be able to turn off the label that identifies it — but it
means you stop AirName from outside the app.

```powershell
Stop-Process -Name airname -Force
```

Logging off or restarting also ends it, since it is an ordinary user-session
process with no service or scheduled-task persistence of its own.

## When the displayed name updates

The name is re-read by `Refresh()`, which re-resolves it from the registry,
updates the tooltip, rebuilds the context menu, and pushes the new string to the
label. `Refresh()` runs on:

| Trigger | Source | Notes |
|---|---|---|
| Every 5 minutes | `System.Windows.Forms.Timer`, `Interval = 300_000` | The steady-state path |
| Session switch | `SystemEvents.SessionSwitch` | Fires on lock, unlock, console connect/disconnect, remote connect/disconnect, logon and logoff |
| Start-up | `AirNameContext` constructor | The initial resolution, logged as `Sharing name is "…"` |

Two more events re-render the label without re-reading the name:

| Trigger | Source | Effect |
|---|---|---|
| Display settings change | `SystemEvents.DisplaySettingsChanged` | `Reposition()` — recomputes size and position for the new resolution or taskbar geometry |
| General user-preference change | `SystemEvents.UserPreferenceChanged` with `Category == General` | `Reposition()` — this is how a light/dark theme switch gets picked up, since the render path re-reads `SystemUsesLightTheme` |

`UpdateName()` short-circuits when the string is unchanged, so a five-minute tick
on a machine whose name has not changed does no drawing work. A genuine change
writes an `INFO` line naming both the old and new value.

Because the session-switch handler fires on unlock, the practical worst case for
a name change to become visible on a shared machine is "the next time someone
touches it", not five minutes.

## Behaviour on a locked screen

AirName is an ordinary interactive process in the user's session running on the
`Default` desktop. The Windows lock screen and the credential provider run on
the separate `Winlogon` secure desktop, which unprivileged applications cannot
draw to. So:

- The label is **not** visible on the lock screen or on the sign-in screen.
- The process keeps running while the session is locked; the timers keep firing
  and the log keeps being written.
- Locking and unlocking each raise `SessionSwitch`, so the name is re-read at
  both ends of a lock.

If you need the machine name on the sign-in screen itself, that is a different
problem with a different solution (the legal-notice caption, or a sign-in
background) and AirName does not address it.

## Multiple monitors

The label is drawn on `Screen.PrimaryScreen` and only there. There is no
per-monitor instance, no monitor enumeration, and no setting to choose a
different display. If a user is looking at a secondary monitor, they will not see
the label — though the tray icon and its tooltip are on the primary taskbar and
remain available.

`DisplaySettingsChanged` fires when monitors are attached, detached or
rearranged, and the label repositions to the (possibly new) primary display.

## DPI and scaling

The project sets no `HighDpiMode` and ships no application manifest, so WinForms
applies its own default for .NET; the app is not per-monitor DPI aware. The
practical consequences:

- Text is measured with GDI+ against the process's DPI context at render time,
  and the label is placed with `Screen.PrimaryScreen.WorkingArea`, which is
  reported in the same coordinate space.
- Changing the scaling factor raises `DisplaySettingsChanged` in most cases,
  which triggers a full re-measure and re-render, so the label usually corrects
  itself.
- There is **no** `WM_DPICHANGED` handling. Moving between displays with
  different scaling factors is not a scenario the label can encounter, since it
  never leaves the primary display.
- If the label ever looks blurry or mis-sized after a scaling change, restarting
  the process re-measures everything cleanly. See
  [Troubleshooting](Troubleshooting).

## Exit behaviour

| Situation | Result |
|---|---|
| Another instance already running | `Main()` returns immediately; exit code 0; nothing logged |
| Normal termination (logoff, `Stop-Process`, shutdown) | The message loop ends, `Log.Info("AirName exiting")` is written if the loop returned normally, tray icon is hidden and disposed, the label is closed, timers are stopped, and the `SetWinEventHook` hook is unhooked |
| Unhandled exception on the UI thread | Logged as `ERROR` with the exception type and message, plus a `DEBUG` line with the full stack, then the standard WinForms `ThreadExceptionDialog` is shown. Choosing **Quit** in that dialog calls `Application.Exit()` |
| Unhandled exception elsewhere | Logged as `ERROR` via the `AppDomain.UnhandledException` handler; the CLR then terminates the process as usual |

AirName defines no exit codes of its own. Every path above ends at the runtime's
default, so a supervising scheduled task sees 0 on a clean exit and a CLR crash
code otherwise.

A log write that fails never changes any of this — every `FileLog` member
swallows its own exceptions by design.
