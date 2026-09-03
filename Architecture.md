# Architecture

AirName is about 540 lines of C# in one file plus a shared logging class. This
page describes how those pieces fit together and why the unusual parts are
unusual.

## Source layout

| Path | Contents |
|---|---|
| `src/AirName.csproj` | Project file — `net10.0-windows`, WinForms, single-file self-contained, embeds the icon |
| `src/Program.cs` | The whole application: `Program`, `AirNameContext`, `NameLabel`, `NativeMethods` |
| `src/FileLog.cs` | `ManagedUtilities.FileLog` — a dependency-free, size-rolled text log copied verbatim between several small utilities |
| `assets/airname.ico` | Application icon; also embedded as a manifest resource and used for the tray |
| `build.ps1` | Dual-architecture publish plus optional Authenticode signing |
| `build-info.yaml` | Packaging metadata for downstream packaging tooling |
| `.github/workflows/ci.yml` | Restore + build on every push and PR to `main` |
| `.github/workflows/release.yml` | Tag-triggered build, zip and GitHub release |

## Types

| Type | Kind | Responsibility |
|---|---|---|
| `Program` | `static class` | Entry point, single-instance mutex, crash handlers, the shared `FileLog` instance |
| `AirNameContext` | `ApplicationContext` | Owns the tray icon, the label and the refresh timer; resolves the name; wires system events |
| `NameLabel` | `Form` | The layered floating label — rendering, positioning, topmost enforcement, fullscreen detection |
| `NativeMethods` | `static class` | `GetDC` / `ReleaseDC` P/Invokes |
| `ManagedUtilities.FileLog` | `sealed class` | Append-only, size-rolled, exception-safe file log |
| `ManagedUtilities.FileLogLevel` | `enum` | `Debug`, `Info`, `Warn`, `Error` |

There is no dependency injection, no interfaces and no NuGet package references
beyond the framework. The `.csproj` has an empty `ItemGroup` apart from the
embedded icon.

## Start-up order

```mermaid
flowchart TD
    A["Main() — STAThread"] --> B{"Global mutex\nacquired?"}
    B -- no --> C["return — silent exit"]
    B -- yes --> D["Register ThreadException +\nUnhandledException handlers"]
    D --> E["Log: version + log path"]
    E --> F["EnableVisualStyles /\nSetCompatibleTextRenderingDefault"]
    F --> G["Application.Run(new AirNameContext())"]
    G --> H["GetFriendlyName()\nHKLM srvcomment -> MachineName"]
    H --> I["Log: sharing name"]
    I --> J["NotifyIcon: embedded icon,\ntooltip, context menu"]
    J --> K["new NameLabel(name).Show()"]
    K --> L["OnShown -> RenderAndPosition()"]
    L --> M["Start 5-minute refresh timer"]
    M --> N["Subscribe SessionSwitch,\nDisplaySettingsChanged,\nUserPreferenceChanged"]
    N --> O["Message loop"]
    O --> P["Log: AirName exiting"]
```

The mutex check happens before anything else, including logging. That is why a
duplicate launch leaves no evidence in the log — by design, so that a
misconfigured autostart firing repeatedly does not fill the log with noise.

## Name resolution

`AirNameContext.GetFriendlyName()` is a static method with a single code path:

1. Open `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters`.
2. If `srvcomment` exists, is a `string`, and is not null/empty/whitespace,
   return it.
3. On any exception, log a `WARN` naming the exception type and message.
4. Return `Environment.MachineName`.

The method is called from the constructor and from every `Refresh()`. It holds
no cache; the registry is the only source of truth and each call re-reads it.
`_name` on the context exists solely so that a *change* can be detected and
logged.

Choosing `srvcomment` rather than a bespoke key is the central design decision.
It means AirName has nothing to configure: any fleet that already sets a server
comment — from an inventory system, an MDM script, a provisioning preflight, or
a technician typing `net config server` — is already configured for AirName.

## The floating label

`NameLabel` is a WinForms `Form` used almost entirely as a handle carrier. It
never paints through `OnPaint`; WinForms' own rendering is bypassed in favour of
`UpdateLayeredWindow`.

### Extended window styles

Set in the `CreateParams` override, so they are applied at window creation:

| Style | Value | Purpose |
|---|---|---|
| `WS_EX_TOOLWINDOW` | `0x00000080` | Keeps the window out of the taskbar and Alt-Tab |
| `WS_EX_NOACTIVATE` | `0x08000000` | The window never becomes the foreground window |
| `WS_EX_LAYERED` | `0x00080000` | Required for `UpdateLayeredWindow` |
| `WS_EX_TRANSPARENT` | `0x00000020` | Hit-testing falls through to windows underneath |
| `WS_EX_TOPMOST` | `0x00000008` | Above ordinary windows from creation |

`ShowWithoutActivation` returns `true` and `WM_NCHITTEST` is answered with
`HTTRANSPARENT` (-1), which belt-and-braces the click-through: even if a hit test
reached the window, it would report "not mine".

### Render path

`RenderAndPosition()` runs on show, on a name change, and on every reposition:

1. Read `SystemUsesLightTheme` and pick the text and shadow colours.
2. Resolve the font by scanning `InstalledFontCollection.Families` for
   `Segoe UI Variable Display`, falling back to `Segoe UI`.
3. Measure the string on a throwaway 1×1 `Bitmap` with anti-aliased text
   rendering; add `PadX * 2` and `PadY * 2` to get the window size.
4. Compute the position. Taskbar height is inferred as
   `Screen.Bounds.Height - Screen.WorkingArea.Height`; anything under 30 px is
   replaced with a hard-coded 48 px, which covers auto-hide taskbars and taskbars
   docked to a side of the screen (in the latter case the inferred height is
   effectively zero).
5. Draw into a `Format32bppArgb` bitmap: clear to transparent, draw the shadow
   offset 1 px right and down, then draw the text.
6. Get a screen DC, create a compatible memory DC, select an `HBITMAP` obtained
   from the bitmap with a zero background colour, and call
   `UpdateLayeredWindow` with `AC_SRC_OVER` / `AC_SRC_ALPHA` /
   `SourceConstantAlpha = 255` and `ULW_ALPHA`.
7. Call `AssertTopmost()` immediately, then release every GDI object in a
   `finally` block.

The result is text composited per-pixel over the taskbar with no rectangle
around it. `SourceConstantAlpha = 255` with `AC_SRC_ALPHA` means the bitmap's own
alpha channel supplies the transparency, which is what makes the anti-aliased
glyph edges blend correctly against both a light and a dark taskbar.

The `finally` block is worth noting because this method runs on every display
change and every theme change: `SelectObject` restores the old bitmap,
`DeleteObject` frees the `HBITMAP`, `DeleteDC` frees the memory DC and
`ReleaseDC` returns the screen DC. Skipping any of these would leak GDI handles
on a process that lives for the whole login session.

## Staying on top

The taskbar aggressively re-asserts its own z-order, so a single
`TopMost = true` is not enough. AirName uses two mechanisms:

| Mechanism | Latency | How |
|---|---|---|
| `SetWinEventHook` on `EVENT_SYSTEM_FOREGROUND` | Immediate | Out-of-context hook (`WINEVENT_OUTOFCONTEXT`) that skips the app's own process (`WINEVENT_SKIPOWNPROCESS`); fires whenever any window takes focus |
| 500 ms polling timer | ≤ 500 ms | Catches z-order changes that do not involve a foreground change, such as a taskbar redraw |

Both call `AssertTopmost()`, which first checks `IsFullscreenAppActive()`. If a
fullscreen app is active it hides the label and returns; otherwise it shows the
label if hidden and calls
`SetWindowPos(HWND_TOPMOST, SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE)`.

The `WinEventDelegate` is stored in a readonly field (`_winEventProc`) purely to
keep it alive — a delegate passed to `SetWinEventHook` and then collected would
crash the process when the hook fired. The hook is released in `Dispose` with
`UnhookWinEvent`.

## Component interaction

```mermaid
flowchart LR
    subgraph Registry
        SC["HKLM ...\\LanmanServer\\Parameters\\srvcomment"]
        TH["HKCU ...\\Themes\\Personalize\\SystemUsesLightTheme"]
    end

    subgraph Process["airname.exe"]
        CTX["AirNameContext"]
        TRAY["NotifyIcon + ContextMenuStrip"]
        LBL["NameLabel (layered window)"]
        LOG["FileLog"]
    end

    subgraph OS["Windows"]
        SE["SystemEvents"]
        HOOK["SetWinEventHook\nEVENT_SYSTEM_FOREGROUND"]
        SH["SHQueryUserNotificationState"]
        ULW["UpdateLayeredWindow"]
    end

    SC --> CTX
    CTX --> TRAY
    CTX --> LBL
    CTX --> LOG
    SE --> CTX
    TH --> LBL
    HOOK --> LBL
    SH --> LBL
    LBL --> ULW
```

## State on disk

AirName owns exactly one file, and only for diagnostics.

| Path | Written by | Lifetime |
|---|---|---|
| `%ProgramData%\ManagedUtilities\logs\airname.log` | `FileLog` | Rolls at 5 MB to `.1`…`.5`; `.5` is deleted on the next roll |
| `%LOCALAPPDATA%\AirName\logs\airname.log` | `FileLog`, when the shared directory is not writable | Same rolling policy |

No registry writes. No settings file. No cache. No temporary files beyond the
single-file host's own extraction directory, which the .NET runtime manages.

The log directory name — `ManagedUtilities` — is shared deliberately.
`FileLog.cs` carries a comment saying it is copied verbatim between several small
tray and command-line utilities, each of which writes `<tool>.log` into the same
folder. That is why the uninstall instructions delete `airname.log*` rather than
the directory.

## Logging design

`FileLog` is deliberately boring: no async, no buffering, no third-party
dependency. Each `Write` formats one line, takes a lock, ensures the directory
exists, rolls if the incoming bytes would push the file past `MaxBytes`, and
appends with `FileMode.Append` / `FileShare.ReadWrite`.

`FileShare.ReadWrite` is what lets you `Get-Content -Wait` the log while AirName
is running.

Every public member is wrapped so that a logging failure cannot change the app's
behaviour or exit code — the class comment states this as a rule. Embedded line
breaks in a message are folded to ` | ` so that one entry is always one line,
which keeps the file greppable.

The format is fixed:

```text
[yyyy-MM-dd HH:mm:ss] LEVEL message
```

Local time, level left-padded to five characters.

## What AirName is not

Worth stating explicitly, because the shape of the code makes the boundaries
clear:

- Not a service. It is a user-session process with no persistence mechanism of
  its own.
- Not an inventory agent. It reports nothing anywhere; the log is local and is
  never uploaded.
- Not a network client. There is no socket, no HTTP client, no telemetry.
- Not privileged. It reads two registry keys and writes one log file.
- Not extensible. There are no plugins, scripts, hooks or templates.
