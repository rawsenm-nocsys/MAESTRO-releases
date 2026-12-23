<div align="center">

<img src=".github/assets/maestro-icon.png" width="112" alt="MAESTRO icon" />

# MAESTRO

**Drone mission planning, flight, and fleet operations in one desktop workspace.**

By [Nocturne Systems](https://nocturnesys.com)

[![Latest release](https://img.shields.io/github/v/release/rawsenm-nocsys/MAESTRO-releases?label=latest&color=EF4444&style=flat-square)](https://github.com/rawsenm-nocsys/MAESTRO-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(64--bit)-1E3A8A?style=flat-square)](#system-requirements)
[![Downloads](https://img.shields.io/github/downloads/rawsenm-nocsys/MAESTRO-releases/total?color=2E2E2E&style=flat-square)](https://github.com/rawsenm-nocsys/MAESTRO-releases/releases)

### [Download for Windows](https://github.com/rawsenm-nocsys/MAESTRO-releases/releases/latest)

</div>

<br />

![MAESTRO planning a campus survey: survey grid and orbit on the map, flight estimate, and pre-flight checks](.github/assets/screenshot-plan.png)

## What MAESTRO does

| | |
|---|---|
| **Plan** | Waypoints, survey grids, orbits, corridors, and facades on a 2D or 3D map, with terrain-aware altitudes, geofences, and camera footprint and overlap |
| **Check** | Pre-flight checks (terrain, battery, airspace, weather, and more), flight time and battery estimates, and a 3D simulation of the whole mission before anything leaves the ground |
| **Link** | Connect with a USB telemetry radio, a flight controller cable, Bluetooth, or Wi-Fi. USB radios are detected automatically |
| **Fly** | Live telemetry, mission progress, camera stills over long-range radio, and safety alerts. MAESTRO never overrides the flight controller |
| **Fleet** | Split one survey across several vehicles, deconflict their paths, and command the whole fleet from one view |
| **Debrief** | Flight logs with replay, onboard recordings played back in sync, and PDF mission and flight reports |

Works with ArduPilot (ArduCopter, ArduPlane, QuadPlane) and PX4 autopilots over MAVLink 2. Planning works fully offline.

![MAESTRO checking a mission in the 3D simulation](.github/assets/screenshot-check.png)

## Install

1. Download **`MAESTRO-Setup-<version>.exe`** from the [latest release](https://github.com/rawsenm-nocsys/MAESTRO-releases/releases/latest).
2. Run it. MAESTRO installs in a few seconds for your Windows account only (no administrator rights needed), adds Start menu and desktop shortcuts, and opens.
3. Enter the license key Nocturne Systems sent you.

> [!NOTE]
> Current builds are not yet code signed, so Windows SmartScreen may show **"Windows protected your PC"** the first time. Choose **More info**, then **Run anyway**. You can confirm the file is genuine with its checksum (below).

**For IT teams:** install silently with `MAESTRO-Setup-<version>.exe /S`. Uninstall from **Settings > Apps**, or silently with `"%LOCALAPPDATA%\MAESTRO\uninstall.exe" /S`.

## Updates

MAESTRO keeps itself up to date. It checks this page shortly after it starts and every few hours, downloads new versions in the background, and installs them the next time you restart or quit. You can check by hand from **Help > Check for updates**, or turn automatic checks off in **Preferences > About**.

Your projects, settings, and licenses are kept through every update, and also if you uninstall.

## System requirements

| | |
|---|---|
| **Operating system** | Windows 10 or 11, 64-bit |
| **Disk space** | About 350 MB, or 1.5 GB with the AI Reports add-in |
| **Graphics** | A GPU with WebGL 2 support is recommended for the 3D views |
| **Internet** | For map imagery, updates, add-in downloads, and license checks. Mission planning works offline |
| **Hardware (to fly)** | A MAVLink telemetry radio or a USB cable to the flight controller. A built-in simulator needs no hardware |

macOS support is planned.

## Verify your download

Every release includes `SHA256SUMS.txt`. In PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash .\MAESTRO-Setup-<version>.exe -Algorithm SHA256
```

The hash must match the line for that file in `SHA256SUMS.txt`. Installed copies check every update's signature before installing it.

## Privacy

Checking for updates sends no information about you, your computer, or your license. Usage statistics are off unless you turn them on. Missions, logs, and recordings stay on your computer unless you choose to share them or connect an online service.

## Licensing and support

MAESTRO is commercial software. It needs a license from Nocturne Systems to open. For licenses, renewals, and support, contact [Nocturne Systems](https://nocturnesys.com).

This repository holds release files only. Issues and source code are not published here.

<br />

<div align="center">
<sub>Copyright © 2026 Nocturne Systems. All rights reserved.<br />Map data © OpenStreetMap contributors, OpenFreeMap, OpenMapTiles. Terrain: Mapzen, AWS Terrain Tiles.</sub>
</div>
