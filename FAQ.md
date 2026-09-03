# FAQ

### What exactly does AirName display?

The value of `srvcomment` under
`HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters`, if it is a
non-blank string. Otherwise the NetBIOS computer name. Nothing else — there is
no asset-tag lookup, no WMI query, no network call.

### Why `srvcomment` rather than a key of AirName's own?

Because it means there is nothing to configure. `srvcomment` is the machine's
server comment, the field `net config server /srvcomment:` sets and the one the
Server service publishes on the network. Most fleets already have a way to set
it. Inventing `HKLM\SOFTWARE\AirName\DisplayName` would have added a
configuration surface to an app whose entire value proposition is not having one.

### How does this compare to the macOS AirName?

The macOS version surfaces the Mac's Sharing Name in the menu bar. This is the
same idea with the platform's own equivalents: the sharing name is `srvcomment`
instead of `HostName`/`ComputerName`, and the menu bar is replaced by a system
tray icon plus a floating label over the taskbar. The label exists because the
Windows tray only shows a tooltip on hover, whereas a macOS menu-bar item can
show text permanently.

### How does this compare to BGInfo?

BGInfo composites a block of system information onto the desktop wallpaper. It
is richer, template-driven, and invisible the moment a window covers the desktop
— which on a machine someone is actually using is most of the time. AirName
shows one string, always, on top of everything, and updates it live. If you need
IP addresses, logged-on user, boot time and free disk on the desktop, use
BGInfo. If you need the room-and-station label visible while someone is working,
use AirName. They coexist fine.

### Does it need administrator rights?

No. AirName reads `HKLM` and `HKCU` and writes a log file. It runs perfectly as
a standard user, and the recommended scheduled-task deployment uses
`RunLevel Limited`.

*Setting* `srvcomment` does require elevation, because it is under `HKLM` — but
that happens during provisioning, not at runtime.

### Does it start itself at login?

No. Nothing in the source writes a `Run` key, creates a shortcut or registers a
task. That is deliberate: on shared machines the admin decides the persistence
mechanism. [Deployment](Deployment) gives two working options — an all-users
Startup-folder shortcut, and a logon-triggered scheduled task using the
`INTERACTIVE` group. The scheduled task is the better choice when users must not
be able to turn it off.

### Per-user or machine-wide?

The binary and the autostart entry are machine-wide. The *process* is always
per-user, because a tray icon and a desktop window can only exist in an
interactive session. Each logged-in user gets their own `airname.exe` — except
that the single-instance mutex is `Global\`-scoped, so on a machine with
multiple simultaneous sessions only the first one gets a running instance.

### Can I run it as a Windows service?

No. Session 0 isolation means a service has no interactive desktop; the tray
icon and the layered window would have nowhere to appear. The same applies to a
`SYSTEM`-context scheduled task with no user. The process would start, log its
start-up lines, and display nothing.

### Is there a way to quit it from the tray?

No. The context menu has exactly three items: the name as a bold disabled
header, a separator, and **Copy Name**. There is no Quit item, which is
intentional for shared devices — the label that identifies the machine should
not be dismissible by whoever is standing at it. Stop it with
`Stop-Process -Name airname -Force`, or log off.

### Why is the label only on the primary display?

Because `RenderAndPosition()` uses `Screen.PrimaryScreen.WorkingArea` and there
is one label instance. There is no monitor enumeration in the source and no
setting to change it. If a user works on a non-primary monitor, make that monitor
the primary in Windows display settings. The tray tooltip is still available on
the primary taskbar.

### Does it show on the lock screen?

No. The lock and sign-in screens run on the separate `Winlogon` secure desktop,
which unprivileged applications cannot draw to. The process keeps running while
locked, and re-reads the name at both lock and unlock because both raise
`SessionSwitch`. If you need identification on the sign-in screen, that is a
different mechanism entirely — a legal-notice caption or a sign-in background.

### Why does the label disappear during a video or a presentation?

Deliberately. `AssertTopmost()` checks `IsFullscreenAppActive()` first — via
`SHQueryUserNotificationState` returning busy / exclusive-Direct3D /
presentation mode, or a foreground window covering the whole primary screen — and
hides the label if so. It comes back within 500 ms of leaving fullscreen. If it
stays hidden, check whether presentation mode is still switched on.

### How quickly does a name change appear?

Within five minutes on the refresh timer, or immediately at the next session
switch — which includes an unlock. In practice that means "the next time someone
touches the machine". Restarting the process makes it instant. The change is
logged with the old and new values.

### Can I change the font, colour, size or position?

Not without editing the source. All of it is compile-time constants: `Segoe UI
Variable Display` 13 pt Bold with a `Segoe UI` fallback, 12 px horizontal and
4 px vertical padding, bottom-left of the primary screen, near-opaque white or
black depending on the system theme. [Configuration](Configuration) lists every
constant and where it lives.

### The text is the wrong colour for my taskbar. Why?

AirName reads `SystemUsesLightTheme` under `HKCU`, which is the value that
governs the taskbar and system chrome — not `AppsUseLightTheme`, which governs
application windows. If those two disagree, or if the taskbar's appearance is
being set by something other than the theme, the label can end up drawing dark
text on a dark taskbar. Align `SystemUsesLightTheme` with the taskbar's actual
appearance.

### Are the GitHub releases signed?

No. The release workflow builds on a hosted runner with no access to a signing
certificate, and the generated release notes say so in bold. Sign the binaries
with your own certificate before distributing them, or build from source with
`build.ps1` and `AIRNAME_CERT_SUBJECT` set on your own build host.

### Why is the executable 110 MB?

`SelfContained=true` with `PublishSingleFile=true` bundles the .NET 10 runtime
and WinForms into the executable, so the target machine needs no runtime
installed. That is the right trade for a fleet tool — one file, no prerequisites,
no version skew — but it does mean a large binary.

### Does it phone home, collect anything, or write to the network?

No. There is no socket, no HTTP client and no telemetry anywhere in the source.
It reads two registry values and writes one local log file. Nothing is uploaded.

### Where are the logs, and can I turn up the verbosity?

`%ProgramData%\ManagedUtilities\logs\airname.log`, falling back to
`%LOCALAPPDATA%\AirName\logs\airname.log` when the shared directory is not
writable. The first `INFO` line of every run names the path it chose. There is no
verbosity switch — the minimum level is already `Debug`, so the app logs
everything it is capable of logging: start-up, the resolved name, every name
change, and every failure.

### Why is the log directory called `ManagedUtilities` rather than `AirName`?

`FileLog.cs` is shared verbatim between several small utilities, each writing
`<tool>.log` into the same folder. That is why the uninstall instructions delete
`airname.log*` rather than removing the directory.

### I launched it twice and nothing happened the second time. Is that a bug?

No. The global mutex `Global\AirName-{7A3F…}` is checked before anything else,
including logging, so a second instance returns immediately with exit code 0 and
leaves no log entry. Note the `Global\` scope: an instance in another session —
a disconnected RDP session, a fast-user-switched account — blocks yours.

### Can I use it as a service-desk identification tool?

That is its main use. A user on the phone can read the label off the screen
without knowing what a hostname is, or right-click the tray icon and use **Copy
Name** to paste it into a ticket. Set `srvcomment` from whatever record your
service desk actually searches on and the two ends line up.

### Are there command-line arguments?

None. `Main()` is declared without a `string[] args` parameter, so anything on
the command line is discarded. `airname.exe` is the whole invocation.
