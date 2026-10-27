# Download and Quick Start

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Getting-Started) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

## Requirements

| Item | Requirement |
| --- | --- |
| Operating system | Intended for Windows 10 / Windows 11; actual coverage depends on system version and client layouts |
| Published builds | Windows x64 EXE and portable ZIP |
| Packaged application | No installation and no separate Python runtime required |
| App Mover | Different source/destination NTFS partitions and sufficient destination space |
| App Compression | An eligible installation directory on NTFS |
| Permissions | Some installation folders and system maintenance operations require administrator privileges |

## Choose the correct download

Open [Releases](https://github.com/jackqiuai/cplus-cleaner/releases) and expand the relevant release's Assets section.

| File | Purpose | How to use it |
| --- | --- | --- |
| `CPlusCleaner.exe` | Run the application directly | Download and double-click |
| `CPlusCleaner-windows-x64.zip` | Keep a complete portable distribution | Extract it to a stable folder, then run `CPlusCleaner.exe` |
| `SHA256SUMS.txt` | Verify download integrity | Compare the relevant entry with your file's SHA-256 |
| `Source code (zip)` / `Source code (tar.gz)` | Inspect or develop the source | Follow [Running from Source](https://github.com/jackqiuai/cplus-cleaner/wiki/Developer-Guide-EN) |

Extract the portable ZIP before running it; do not run it from an archiver's temporary preview folder. If the release does not include the required binary, check successful [Windows build runs](https://github.com/jackqiuai/cplus-cleaner/actions/workflows/build-windows.yml). Actions artifacts generally require GitHub sign-in to download and correspond to a particular commit, which may differ from the published release.

Optional integrity check, from the download folder in PowerShell:

```powershell
Get-FileHash -LiteralPath .\CPlusCleaner.exe -Algorithm SHA256
```

Compare the entire hash with the matching entry in that release's `SHA256SUMS.txt`. A matching checksum confirms file consistency, not that every feature has been verified on your computer.

## Recommended first session

1. Place the EXE or extracted portable folder where you intend to keep it.
2. Launch it. The initial interface follows the Windows display language: Chinese for Chinese systems, English otherwise. You can change it under Settings → Language.
3. Open Drive Cleanup and keep the default scan categories for your first scan.
4. Click **Scan**, wait for completion, and review the categories, sizes, and checkboxes. Deselect anything you do not intend to remove.
5. Only after confirming that you no longer need the selected files, click **Delete**. This permanently deletes them without using the Recycle Bin.
6. Read the completion message, skipped/failed items, and Activity Log before proceeding to other features.

A large file is not necessarily disposable. Back up important chat attachments, downloads, and documents. Use App Mover for supported installed applications rather than moving their program files individually.

## Home-screen scan

The home screen can scan eight selected features. See [Interface and Scanning](https://github.com/jackqiuai/cplus-cleaner/wiki/Interface-and-Scanning-EN).

**Exception to read-only scanning:** Adopting a completed Popup Blocker result enables supported close/hide rules. Deselect Popup Blocker first if you only want disk-usage information. Other file scans do not automatically delete, move, compress, or uninstall their candidates.

## When administrator privileges are needed

Wait for the current task to finish and use **Exit** to close the existing process completely. When required, right-click the EXE and choose **Run as administrator**. Component-store analysis may request UAC elevation separately. Elevation does not remove protected-path, service, or changed-file restrictions.

## Closing and relaunching

When close-to-tray is enabled, the window's × button only hides it. Use **Exit** from the application or tray menu to stop the process. Starting it again normally activates the existing instance.

Settings, logs, and recovery records are stored under `%LOCALAPPDATA%\CCLEANNER\`, not beside the EXE. See [Backup and Recovery](https://github.com/jackqiuai/cplus-cleaner/wiki/Backup-and-Recovery-EN).
