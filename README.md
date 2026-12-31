# SRFS Net Monitor — Public Releases

This repository hosts **public binary releases** and the **automatic update feed** (`update_manifest.json`) for **SRFS Net Monitor v2**.

> **Source code is maintained separately in a private repository.**

## Fresh PC Deployment
Download **`SRFS_NetMonitor_Setup_v2.0.3.exe`** from the [Releases](https://github.com/prathhham/srfs-netmonitor-releases/releases/latest) page and run it as Administrator to install **Admin Console**, **Managed Workstation Agent**, and/or **TLS Relay Server**.

## Release Assets
- `SRFS_NetMonitor_Setup_v2.0.3.exe` — Combined Setup Installer (Console + Agent + Relay)
- `SRFS_Console.exe` — Admin Console (auto-update asset)
- `SRFS_Agent.exe` — Managed Workstation Agent (auto-update asset; push via Console **System → Updates → Agents**)
- `update_manifest.json` — Release metadata and SHA-256 checksums

## Automatic Updates
Existing SRFS Net Monitor Consoles check:
```text
https://api.github.com/repos/prathhham/srfs-netmonitor-releases/releases/latest
```
No token is required for public release checks.