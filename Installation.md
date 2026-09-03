# Installation

AirName ships as a single self-contained executable. There is no MSI, no
Chocolatey/NuGet package and no winget manifest in this repository — installing
it means putting `airname.exe` on disk and arranging for it to run. That is
deliberate: the app has no service, no driver, no per-machine state and no
uninstall logic to run.

## Requirements

| Requirement | Value | Source |
|---|---|---|
| Operating system | Windows 10 1903 or later, or Windows 11 | `README.md` |
| Architectures | x64, arm64 | Release workflow publishes `win-x64` and `win-arm64` |
| .NET runtime | None — the runtime is embedded | `SelfContained=true`, `PublishSingleFile=true` in `src/AirName.csproj` |
| Privileges to run | Standard user | Only reads `HKLM` and `HKCU`; writes nothing outside its log |
| Privileges to set the name | Administrator | Writing `srvcomment` under `HKLM` requires elevation |

The executable is roughly 110 MB on x64 and 120 MB on arm64 because the .NET
runtime and WinForms are bundled into it. Size it into your package accordingly.

Do not run the x64 build on arm64 hardware if you can avoid it. It works under
emulation but you pay the translation cost on a process that lives for the whole
login session.

## Method 1 — release artifact (recommended)

Every tag matching `v*` produces a GitHub release with two zip files, each
containing exactly one file, `airname.exe`.

| Artifact | Contents | Runtime identifier |
|---|---|---|
| `airname-x64.zip` | `airname.exe` | `win-x64` |
| `airname-arm64.zip` | `airname.exe` | `win-arm64` |

Download the archive that matches the machine's architecture and expand it into
a permanent location. `C:\Program Files\AirName` is the path the packaging
metadata (`build-info.yaml`) uses, so prefer it unless you have a reason not to.

```powershell
$url = 'https://github.com/windowsadmins/airname/releases/latest/download/airname-x64.zip'
Invoke-WebRequest -Uri $url -OutFile "$env:TEMP\airname-x64.zip"
Expand-Archive -Path "$env:TEMP\airname-x64.zip" -DestinationPath 'C:\Program Files\AirName' -Force
```

### Release binaries are unsigned

The GitHub Actions release workflow builds on a hosted runner and does not have
access to a code-signing certificate, so the artifacts it publishes carry no
Authenticode signature. The generated release notes say so explicitly.

If your fleet enforces WDAC, AppLocker publisher rules, or SmartScreen
reputation, sign the executable with your own certificate before distributing
it. Signing after expansion, before packaging:

```powershell
signtool sign /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 /n "Your Certificate Name" 'C:\Program Files\AirName\airname.exe'
```

[Deployment](Deployment) covers packaging the signed binary for a fleet.

## Method 2 — build from source

Use this when you want a signed binary produced on your own build host, or when
you are working on the code. Full detail is on [Development](Development).

Requires the .NET 10 SDK. The repository's build script publishes both
architectures into `release/x64` and `release/arm64`:

```powershell
git clone https://github.com/windowsadmins/airname.git
cd airname
./build.ps1 -NoSign
```

To have `build.ps1` sign the output, tell it which certificate to look for via
the `AIRNAME_CERT_SUBJECT` environment variable, or pass a thumbprint directly:

```powershell
$env:AIRNAME_CERT_SUBJECT = 'Your Organization'
./build.ps1
```

```powershell
./build.ps1 -Thumbprint ABCDEF0123456789ABCDEF0123456789ABCDEF01
```

The script refuses to guess: with no `AIRNAME_CERT_SUBJECT` and no
`-Thumbprint`, it warns and produces unsigned binaries rather than matching an
arbitrary certificate with a wildcard.

## Starting it

Installing the file does nothing on its own. AirName has **no self-registering
autostart** — nothing in `Program.cs` writes a `Run` key, creates a shortcut, or
registers a scheduled task. You start it once by hand to test:

```powershell
& 'C:\Program Files\AirName\airname.exe'
```

and you arrange for it to start at login as part of deployment. The two
mechanisms that work are a shortcut in the Startup folder and a logon-triggered
scheduled task; both are written out on [Deployment](Deployment).

## Verification

The process should be running exactly once. The global mutex guarantees a second
launch exits immediately, so a duplicate here means something is very wrong:

```powershell
Get-Process airname -ErrorAction SilentlyContinue | Select-Object Id, Path, StartTime
```

Confirm the label rendered. AirName writes an `INFO` line at start-up naming the
version and log path, and a second line stating the name it resolved:

```powershell
Get-Content 'C:\ProgramData\ManagedUtilities\logs\airname.log' -Tail 20
```

Expect something shaped like this:

```text
[2026-09-03 08:12:44] INFO  AirName 1.4.0.0 starting (log: C:\ProgramData\ManagedUtilities\logs\airname.log)
[2026-09-03 08:12:44] INFO  Sharing name is "Lab A - Station 07"
```

Check that the string AirName will display is the one you expect:

```powershell
(Get-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters' -Name srvcomment -ErrorAction SilentlyContinue).srvcomment
```

If that returns nothing, AirName will show `$env:COMPUTERNAME` instead.

## Upgrading

Stop the running process, replace the file, start it again. There is no
migration step and no state that survives across versions other than the log.

```powershell
Stop-Process -Name airname -Force -ErrorAction SilentlyContinue
Expand-Archive -Path "$env:TEMP\airname-x64.zip" -DestinationPath 'C:\Program Files\AirName' -Force
& 'C:\Program Files\AirName\airname.exe'
```

The executable is locked while it runs, so the replace will fail with a sharing
violation if you skip the `Stop-Process`.

## Uninstall

Stop the process, delete the directory, and remove whatever autostart entry you
created.

```powershell
Stop-Process -Name airname -Force -ErrorAction SilentlyContinue
Remove-Item 'C:\Program Files\AirName' -Recurse -Force
```

Remove a Startup-folder shortcut:

```powershell
Remove-Item "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\StartUp\AirName.lnk" -Force -ErrorAction SilentlyContinue
```

Remove a logon scheduled task:

```powershell
Unregister-ScheduledTask -TaskName 'AirName' -Confirm:$false -ErrorAction SilentlyContinue
```

The log directory is shared with other utilities that use the same `FileLog`
component, so delete the log file rather than the folder:

```powershell
Remove-Item 'C:\ProgramData\ManagedUtilities\logs\airname.log*' -Force -ErrorAction SilentlyContinue
```

Uninstalling AirName does not clear `srvcomment`. That value belongs to the
LanmanServer service and to whatever set it; leave it unless you set it purely
for AirName's benefit.
