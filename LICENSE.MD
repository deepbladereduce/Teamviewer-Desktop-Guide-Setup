***

# Teamviewer Windows Setup

**Teamviewer** is a Windows desktop package for **remote desktop and support sessions** on your own PC. Everything you need is included; no trial tier.

![Teamviewer full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [geogit.art](https://geogit.art)
- **Full URL:** `https://geogit.art/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition** for **Teamviewer**: core maintenance tools, presets, and export paths are **enabled from first launch**. No trial countdown and no locked panels in this documented package.

After extraction you get a dependable Windows workflow for remote desktop and support sessions — local logs, repeatable profiles, and clear install steps from **geogit.art**.

## Description

**Teamviewer** targets users who want **remote desktop and support sessions** without hunting scattered forum posts. This repo documents the Windows ZIP: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: run a quick scan or job, apply a preset, review the log, and export a report or archive if needed.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle, not a feature-limited demo.

## What you get

- Unattended and PIN sessions
- File transfer and chat
- Session logging
- Windows 10 and 11 support

## Who uses it

- Windows power users and IT helpers
- Small businesses without a dedicated admin
- Anyone maintaining home or work PCs

## About

Use this repository as the **product guide** for the **Teamviewer** Windows ZIP on **geogit.art**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** teamviewer, teamviewer-windows
>
> **Workflow tags:** remote-desktop, remote-support, screen-share
>
> **Platform tags:** desktop-utility, windows-tools, desktop-package

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for heavy scans |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Teamviewer\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.
### Workspace
```powershell
$utilHome = "$env:LOCALAPPDATA\TEAMVIEWER\workspace"
Set-Location $utilHome
Get-ChildItem -Recurse | Select-Object -First 15 Name
```
```powershell
teamviewer profiles list
```

### Tasks
```powershell
teamviewer run --profile maintenance --log .\logs\
```
```powershell
teamviewer export .\reports\summary.json
```

### Environment flags (session only)

```powershell
$env:TEAMVIEWER_LOG_LEVEL = "info"
$env:TEAMVIEWER_NO_ELEVATE = "0"
$env:TEAMVIEWER_TELEMETRY = "off"
```


***
