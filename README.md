# SRFS Net Monitor — Public Releases

This repository hosts **public binary releases** and the **automatic update feed** (`update_manifest.json`) for **SRFS Net Monitor v2**.

> **Source code is maintained separately in a private repository.**

## Latest Release
Download the latest version from the [Releases](https://github.com/prathhham/srfs-netmonitor-releases/releases/latest) page:
- `SRFS_Console.exe` — Admin Console
- `SRFS_Agent.exe` — Managed Workstation Agent (push via Console **System → Updates → Agents**)
- `update_manifest.json` — Release metadata and SHA-256 checksums

## Automatic Updates
Existing SRFS Net Monitor Consoles check:
```text
https://api.github.com/repos/prathhham/srfs-netmonitor-releases/releases/latest
```
No token is required for public release checks.