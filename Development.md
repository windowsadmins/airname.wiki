# Development

## Prerequisites

| Tool | Version | Needed for |
|---|---|---|
| .NET SDK | 10.0.x | Building and publishing |
| Windows | 10 1903+ or 11 | Running and debugging; the project targets `net10.0-windows` |
| Windows SDK | Any recent | Only if you want `build.ps1` to sign — it locates `signtool.exe` under `Windows Kits\10\bin` |
| PowerShell | 5.1 or 7+ | `build.ps1` |

The project sets `EnableWindowsTargeting`, so a restore succeeds on a non-Windows
host, but a WinForms app that P/Invokes `user32`, `gdi32` and `shell32` only
runs on Windows.

## Repo layout

```text
airname/
  .github/workflows/ci.yml       restore + build on push/PR to main
  .github/workflows/release.yml  tag-triggered build, zip, GitHub release
  assets/airname.ico             app icon, also embedded as a resource
  build.ps1                      dual-arch publish + optional signing
  build-info.yaml                packaging metadata
  src/AirName.csproj             project file
  src/Program.cs                 the entire application
  src/FileLog.cs                 shared logging class
  LICENSE                        MIT
  README.md
```

`bin/`, `obj/`, `publish/` and `release/` are gitignored.

## Building

Fast inner loop:

```powershell
dotnet build src/AirName.csproj
```

Run it straight from the build output — it is a `WinExe`, so there is no console
window and no output to watch; use the log.

```powershell
dotnet run --project src/AirName.csproj
```

Publish exactly what CI publishes, for one architecture:

```powershell
dotnet publish src/AirName.csproj -c Release -r win-x64 --self-contained -o publish/win-x64
```

Publish both architectures with the repository script:

```powershell
./build.ps1 -NoSign
```

Output lands in `release/x64/airname.exe` and `release/arm64/airname.exe`, and
the script prints the size of each.

### `build.ps1` parameters

| Parameter | Type | Effect |
|---|---|---|
| `-Sign` | switch | Require signing; throws if no certificate is found |
| `-NoSign` | switch | Skip signing entirely; overrides `-Sign` |
| `-Thumbprint` | string | Sign with this specific certificate thumbprint, skipping auto-detection |
| `-Configuration` | string | MSBuild configuration; defaults to `Release` |

Auto-detection reads `AIRNAME_CERT_SUBJECT` from the environment and searches
`Cert:\CurrentUser\My` then `Cert:\LocalMachine\My` for the newest non-expired
certificate with a private key whose subject contains that substring. With the
variable unset it warns and produces unsigned output rather than falling back to
a match-anything wildcard.

Signing uses:

```powershell
signtool sign /sha1 $Thumbprint /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 airname.exe
```

The script cleans `release/` at the start of every run, throws if
`dotnet publish` returns non-zero, throws if the expected `airname.exe` is
missing, and throws if signing fails. There are no silent partial builds.

## Project properties that matter

| Property | Value | Why |
|---|---|---|
| `OutputType` | `WinExe` | No console window for a tray app |
| `TargetFramework` | `net10.0-windows` | Windows-only surface: WinForms, registry, `SystemEvents` |
| `UseWindowsForms` | `true` | `NotifyIcon`, `Form`, `ApplicationContext`, the message loop |
| `Nullable` | `enable` | The code uses `?` and `!` deliberately; keep it clean |
| `AssemblyName` | `airname` | Produces `airname.exe`, lower case, matching the log stem |
| `PublishSingleFile` / `SelfContained` | `true` | One file, no runtime prerequisite on the target |
| `IncludeNativeLibrariesForSelfExtract` | `true` | Bundles the native GDI+/WinForms bits into the single file |
| `EnableWindowsTargeting` | `true` | Restore works on non-Windows build hosts |
| `ApplicationIcon` | `..\assets\airname.ico` | Explorer icon |
| `EmbeddedResource` | `..\assets\airname.ico` linked as `airname.ico` | The tray icon is loaded from manifest resources at runtime |

The single-file setting means the icon cannot be loaded from a path beside the
executable, which is why `LoadEmbeddedIcon()` scans
`Assembly.GetManifestResourceNames()` for anything ending in `.ico` rather than
hard-coding a resource name.

## Tests

There is no test project in this repository and the CI workflow runs no test
step. Verification is manual. The things worth checking by hand after a change:

| Area | How to exercise it |
|---|---|
| Name resolution | Set, blank, delete and corrupt `srvcomment`; confirm each falls back correctly and logs |
| Refresh | Change `srvcomment` while running; lock and unlock; confirm the "changed from … to …" line |
| Theme | Toggle `SystemUsesLightTheme` and confirm the label re-renders with inverted colours |
| Fullscreen | Play a video full-screen; confirm the label hides and returns within half a second |
| Click-through | Click Start and the taskbar through the label |
| Display change | Change resolution, change the primary display, dock/undock |
| Single instance | Launch twice; confirm the second exits and logs nothing |
| Log rolling | Point a `FileLog` at a small `maxBytes` and confirm `.1`…`.5` shift correctly |

`FileLog` is the one piece designed to be unit-testable: its constructor takes an
arbitrary path, `FormatLine` is a pure static, and `GenerationPath` exposes the
roll naming. If you add a test project, start there.

## CI workflow

`.github/workflows/ci.yml` runs on pull requests to `main` and on pushes to
`main`.

| Aspect | Value |
|---|---|
| Runner | `windows-latest` |
| Timeout | 30 minutes |
| Concurrency | Grouped by ref with `cancel-in-progress: true` |
| Permissions | `contents: read` |
| .NET | `10.0.x` via `actions/setup-dotnet` |
| Cache | `~\.nuget\packages`, keyed on the hashes of `*.csproj`, `Directory.Build.props`, `Directory.Packages.props` |
| Steps | `dotnet restore` then `dotnet build --configuration Release --no-restore` |

It builds a single default-RID Release configuration. It does not publish, does
not run tests, and does not produce artifacts. A green CI run means "it
compiles".

## Release workflow

`.github/workflows/release.yml` is triggered by pushing a tag matching `v*`. It
needs `contents: write` to create the release.

The sequence:

1. Check out, set up .NET `10.0.x`, restore the NuGet cache.
2. Derive the version by stripping a leading `v` from `github.ref_name`, and
   write it to `$GITHUB_OUTPUT`.
3. For each of `win-x64` and `win-arm64`, run `dotnet publish -c Release -r <rid>
   --self-contained` with `-p:Version`, `-p:AssemblyVersion` and `-p:FileVersion`
   all set to the derived version, then `Compress-Archive` just `airname.exe`
   into `release/airname-<arch>.zip`.
4. Build the release notes: a **Build info** section naming the .NET SDK version,
   the runner OS and a link to the workflow run, then GitHub's auto-generated
   notes, then a **Signing for enterprise deployment** section.
5. `gh release create <tag> <artifacts> --title "AirName <tag>" --notes <notes>`.

Two details of the notes generation are deliberate. The auto-generated notes are
post-processed to strip ` by @user in ` down to ` in `, and every `New
Contributors` heading and "made their first contribution" line is removed — the
release notes carry no contributor handles. The build info section states in
bold that the artifacts are **unsigned**, and the signing section shows the
`signtool` loop an admin should run before distributing them.

### Cutting a release

Tag on `main` and push the tag:

```powershell
git tag v1.4.0
git push origin v1.4.0
```

The version embedded in the assembly comes from the tag, so `v1.4.0` produces
`AssemblyVersion 1.4.0`. That version is what appears in the first log line of
every run, which makes the log the authoritative record of what is deployed.

Note that the release workflow does not depend on CI having passed — it is
triggered by the tag alone. Tag a commit you have already seen go green.

## Conventions

**One file, three types.** `Program.cs` holds the entry point, the application
context and the label. Resist splitting it until it earns the split; the whole
app is smaller than most single classes.

**`FileLog.cs` is copied, not owned.** Its class comment says it is shared
verbatim between several small utilities. Do not add AirName-specific behaviour
to it, do not add dependencies to it, and do not reference anything outside the
base class library from it. If AirName needs different logging, wrap it.

**Logging is for the absent operator.** A tray app has no console; the log is the
only record of what happened. Log start-up, every change to the displayed name,
and every failure — and nothing else. The five-minute timer must not write a line
when nothing changed.

**Failures degrade, they do not crash.** Every external read has a fallback:
`srvcomment` falls back to the machine name, the theme falls back to dark, the
icon falls back to `SystemIcons.Information`, the shared log directory falls back
to the user profile. Preserve that.

**Free every GDI object.** `RenderAndPosition()` runs on display and theme
changes over a session that may last weeks. The `finally` block that releases the
DCs and the `HBITMAP` is not optional.

**Keep the delegate alive.** `_winEventProc` is a field, not a lambda passed
inline, because `SetWinEventHook` does not root its callback and a collected
delegate crashes the process when the hook fires.

**Nullable is enabled.** Keep new code warning-clean.

## Debugging tips

Attaching a debugger to a topmost click-through window is awkward; the log is
usually faster. Tail it in a second window while you reproduce:

```powershell
Get-Content "$env:ProgramData\ManagedUtilities\logs\airname.log" -Wait -Tail 5
```

To exercise the fallback logging path without changing ACLs, construct a
`FileLog` against a temporary path — the public constructor exists precisely so
callers with their own path policy can point it anywhere.

To test the single-instance behaviour you must release the mutex, which means
stopping the running process; the mutex is `Global\`-scoped so another session's
instance blocks yours.

To test fullscreen hiding without a game, press F11 in a browser — that produces
`QUNS_BUSY`.

## Contributing

Fork, branch, open a pull request against `main`. CI builds every PR. Keep
changes proportionate to the size of the app: this is a tool that does one thing,
and the strongest argument against a feature is that it would require a
configuration file.

The repository is public. Do not include machine names, user names, internal
hostnames, certificate subjects or organisation-identifying strings in code,
comments, test data, commit messages or issues.
