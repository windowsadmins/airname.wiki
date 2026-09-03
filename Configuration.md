# Configuration

AirName has no configuration file. It reads no JSON, no YAML, no `.ini`, no
`app.config`, and it accepts no command-line arguments — `Main()` is declared as
`static void Main()` with no `string[] args` parameter, so anything you pass on
the command line is discarded before the app sees it.

Everything AirName's behaviour depends on comes from two registry values, both
of which are ordinary Windows settings owned by other components. AirName reads
them; it never writes them.

## Runtime inputs

| Hive | Key | Value | Type | Read by | Default when absent |
|---|---|---|---|---|---|
| `HKLM` | `SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters` | `srvcomment` | `REG_SZ` | `AirNameContext.GetFriendlyName()` | Falls back to `Environment.MachineName` |
| `HKCU` | `SOFTWARE\Microsoft\Windows\CurrentVersion\Themes\Personalize` | `SystemUsesLightTheme` | `REG_DWORD` | `NameLabel.IsLightMode()` | Treated as dark mode (`0`) |

Nothing else is read at runtime. There is no `HKLM\SOFTWARE\AirName` key, no
policy key, and no per-user preference store.

### `srvcomment` — the displayed name

This is the machine's *server comment*, the same field the Server service
publishes on the network and the same one `net config server /srvcomment:` sets.
AirName reuses it rather than inventing its own key precisely because most
provisioning systems already have a way to set it.

The value is used verbatim if it is a string and
`string.IsNullOrWhiteSpace` is false. That means:

| Stored value | Displayed |
|---|---|
| `Lab A - Station 07` | `Lab A - Station 07` |
| *(value missing)* | The computer name |
| `""` (empty string) | The computer name |
| `"   "` (whitespace only) | The computer name |
| A `REG_DWORD` or other non-string type | The computer name |

If reading the key throws — a permission problem, a corrupt hive — AirName
catches the exception, writes a `WARN` line to the log naming the exception type
and message, and falls back to the computer name. It never fails to display
something.

There is no length limit applied to the label text. The tray **tooltip** is
truncated to 127 characters (`Truncate(name, 127)`), which is the Shell's
`NOTIFYICONDATA.szTip` limit; the floating label renders the full string at
whatever width it measures to.

### `SystemUsesLightTheme` — text colour

This is the standard Windows personalisation value that controls whether the
taskbar and Start menu use the light theme. AirName reads it to decide which of
two colour pairs to draw with:

| `SystemUsesLightTheme` | Text colour (ARGB) | Shadow colour (ARGB) |
|---|---|---|
| `1` (light taskbar) | `230, 0, 0, 0` — near-opaque black | `80, 255, 255, 255` — faint white |
| `0`, missing, wrong type, or unreadable | `230, 255, 255, 255` — near-opaque white | `80, 0, 0, 0` — faint black |

Note the hive: this is `HKEY_CURRENT_USER`, so the colour follows the logged-in
user's theme, not a machine setting. Note also that AirName reads
`SystemUsesLightTheme` (taskbar/system chrome), not `AppsUseLightTheme`
(application windows) — those are independently settable, and AirName correctly
follows the one that governs the surface it draws over.

The read is wrapped in a bare `catch { }`; a failure here is silent and yields
the dark-mode colours.

## Build-time environment variables

These affect how the binary is produced, not how it runs. They are only
meaningful to `build.ps1` on a build host.

| Variable | Consumed by | Effect | Default |
|---|---|---|---|
| `AIRNAME_CERT_SUBJECT` | `build.ps1` → `Find-SigningCert` | Substring matched against certificate subjects in `Cert:\CurrentUser\My` then `Cert:\LocalMachine\My`; the newest non-expired match with a private key is used to sign | Unset — the script warns and produces unsigned binaries |

`build.ps1` deliberately refuses to search with an empty subject, because
`-like "**"` would match any certificate in the store and sign with whatever it
found first. If you want signing, set the variable or pass `-Thumbprint`.

## Hard-coded values

These are compile-time constants. Changing any of them means editing the source
and rebuilding — there is no runtime override.

| Constant | Value | Where | Meaning |
|---|---|---|---|
| Refresh interval | 300,000 ms (5 minutes) | `AirNameContext` | How often the name is re-read from the registry |
| Topmost re-assert interval | 500 ms | `NameLabel._topmostTimer` | Polling fallback that keeps the label above the taskbar |
| Primary font | `Segoe UI Variable Display`, 13 pt, Bold | `NameLabel.NameFont` | Used when the family is installed |
| Fallback font | `Segoe UI`, 13 pt, Bold | `NameLabel.FallbackFont` | Used when `Segoe UI Variable Display` is not in `InstalledFontCollection` |
| Horizontal padding | 12 px | `NameLabel.PadX` | Added on each side of the measured text |
| Vertical padding | 4 px | `NameLabel.PadY` | Added above and below the measured text |
| Label X | `WorkingArea.Left + 4` | `RenderAndPosition()` | Bottom-left of the primary screen |
| Label Y | `WorkingArea.Bottom + (taskbarHeight - h) / 2` | `RenderAndPosition()` | Vertically centred in the taskbar strip |
| Assumed taskbar height | 48 px | `RenderAndPosition()` | Used when the measured `Bounds.Height - WorkingArea.Height` is under 30 px |
| Drop-shadow offset | 1 px right, 1 px down | `RenderAndPosition()` | Drawn before the main text |
| Tooltip length cap | 127 characters | `AirNameContext.Truncate` | Shell tray tooltip limit |
| Single-instance mutex | `Global\AirName-{7A3F2E1B-4C5D-6E7F-8A9B-0C1D2E3F4A5B}` | `Program.Main` | Session-spanning, so one instance per machine |
| Log max size | 5 MB (`5L * 1024 * 1024`) | `FileLog.DefaultMaxBytes` | Roll threshold |
| Log generations | 5 | `FileLog.DefaultGenerations` | `.1` through `.5`, newest is `.1` |
| Minimum log level | `Debug` | `FileLog.MinimumLevel` | Everything is written; not adjustable without code changes |

## Log file location

Not configurable, but resolved at runtime, so it is worth stating exactly. The
log is created by `FileLog.ForTool("airname", "AirName")`, which picks:

| Order | Path | Chosen when |
|---|---|---|
| 1 | `%ProgramData%\ManagedUtilities\logs\airname.log` | The directory can be created and the file opened for append |
| 2 | `%LOCALAPPDATA%\AirName\logs\airname.log` | The shared directory is not writable (typical for a standard user before the folder ACL is relaxed) |
| 3 | `%TEMP%\AirName\logs\airname.log` | `LocalApplicationData` cannot be resolved at all |

The chosen path is echoed in the first `INFO` line of every run, which is the
reliable way to find it:

```powershell
Get-Content "$env:ProgramData\ManagedUtilities\logs\airname.log" -Tail 5
```

```powershell
Get-Content "$env:LOCALAPPDATA\AirName\logs\airname.log" -Tail 5
```

## Setting the sharing name

Two equivalent ways, both requiring an elevated shell. The `net config` form
also nudges the Server service; the registry form is what AirName actually
reads.

```powershell
net config server /srvcomment:"Lab A - Station 07"
```

```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters' -Name 'srvcomment' -Value 'Lab A - Station 07' -Type String
```

A running AirName picks up the change within five minutes, or immediately on the
next session switch. To see it right away, restart the process.

For a fleet, set this during provisioning from whatever authoritative record you
have for the machine — asset tag, room and station number, or an inventory
export. [Deployment](Deployment) has a worked example.

## Worked example: a lab machine

There is no config file to show, so here is the complete configured state of a
machine running AirName, expressed as the commands that produce it.

Set the name, from an elevated shell during provisioning:

```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters' -Name 'srvcomment' -Value 'Lab A - Station 07' -Type String
```

Place the binary:

```powershell
Expand-Archive -Path airname-x64.zip -DestinationPath 'C:\Program Files\AirName' -Force
```

Make the shared log directory writable by interactive users, so the log lands in
the machine-wide location rather than each user's profile:

```powershell
icacls 'C:\ProgramData\ManagedUtilities\logs' /grant '*S-1-5-32-545:(OI)(CI)M'
```

Start it for every user at logon:

```powershell
$shell = New-Object -ComObject WScript.Shell
$lnk = $shell.CreateShortcut("$env:ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp\AirName.lnk")
$lnk.TargetPath = 'C:\Program Files\AirName\airname.exe'
$lnk.Save()
```

The resulting state:

| Setting | Value |
|---|---|
| Displayed name | `Lab A - Station 07` |
| Binary | `C:\Program Files\AirName\airname.exe` |
| Log | `C:\ProgramData\ManagedUtilities\logs\airname.log` |
| Autostart | All-users Startup folder shortcut |
| Text colour | Follows each user's `SystemUsesLightTheme` |
