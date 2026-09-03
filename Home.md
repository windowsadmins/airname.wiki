# AirName for Windows

AirName is a small tray application that answers one question for the person
standing in front of a shared machine: **which computer is this?**

It reads the machine's *sharing name* — the `srvcomment` value that
`net config server /srvcomment:` writes — and shows it in two places: a floating
text label pinned to the bottom-left of the taskbar, and the tooltip on a system
tray icon. There is no window to arrange, no configuration file to deploy, and
nothing for the user to click. It reads a value your provisioning system has
already set and puts it on the screen.

This is the Windows counterpart of
[AirName for macOS](https://github.com/rodchristiansen/airname), which surfaces
the Mac's Sharing Name in the menu bar. It occupies the same niche on Windows
that BGInfo does, with a much narrower scope: no desktop wallpaper rewriting, no
templates, no system inventory — one string, always visible, live-updated.

The implementation is a single self-contained .NET 10 WinForms executable
(`airname.exe`) built for x64 and arm64. The floating label is a Win32 layered
window drawn with `UpdateLayeredWindow`, so it is per-pixel alpha-composited text
with no window chrome and no background, and it is transparent to mouse input.

## Where the name comes from

| Source | Precedence | Notes |
|---|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters\srvcomment` | First | Used when present and not blank/whitespace |
| `Environment.MachineName` (the NetBIOS computer name) | Fallback | Used when `srvcomment` is missing, empty, or the read throws |

That is the entire input surface for the displayed string. See
[Configuration](Configuration) for the full list of values AirName reads.

## Quick start

Grab `airname-x64.zip` from the
[Releases page](https://github.com/windowsadmins/airname/releases), expand it,
and put `airname.exe` somewhere permanent.

```powershell
Expand-Archive -Path airname-x64.zip -DestinationPath 'C:\Program Files\AirName' -Force
```

Set a sharing name if the machine does not already have one. This needs an
elevated shell:

```powershell
net config server /srvcomment:"Lab A - Station 07"
```

Run it. There is no installer and no service; the executable is the whole app.

```powershell
& 'C:\Program Files\AirName\airname.exe'
```

The label appears at the bottom-left of the primary display over the taskbar and
a tray icon appears in the notification area. AirName does **not** register
itself to run at login — that is the deploying admin's job, and
[Deployment](Deployment) gives two supported ways to do it.

## Contents

| Page | What it covers |
|---|---|
| [Installation](Installation) | Supported Windows builds, release artifacts, manual install, verification, uninstall |
| [Configuration](Configuration) | Every registry value and environment variable the code reads, with defaults |
| [Usage](Usage) | The tray menu, the tooltip, the floating label, refresh triggers, how to quit |
| [Architecture](Architecture) | Components, start-up order, the layered-window render path, the topmost strategy |
| [Deployment](Deployment) | Shipping to a fleet of shared machines and starting it at login |
| [Troubleshooting](Troubleshooting) | Symptom → cause → fix, log locations, the known display limitations |
| [Development](Development) | Repo layout, building, the CI and release workflows, conventions |
| [FAQ](FAQ) | Questions an admin coming from the macOS tool or from BGInfo will ask |

## Honest limitations

These are properties of the current source, documented here so you find them
before you deploy rather than after:

- The label is drawn on `Screen.PrimaryScreen` only. It never appears on a
  secondary display.
- The tray menu has no **Quit** item. See [Usage](Usage) for how to stop it.
- There is no configuration file, no command-line arguments and no way to change
  the font, colour, or position without rebuilding.
- Nothing in the app registers autostart. See [Deployment](Deployment).
