# CPlus Cleaner User Manual

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-ZH)

CPlus Cleaner is an open-source Windows disk cleanup and storage management utility. It includes Drive Cleanup, Chat Cleanup, Large File Mover, App Mover, App Compression, Duplicate Cleanup, Privacy Cleanup, App Uninstaller, Popup Blocker, and System Management.

**Applies to version 1.1.0. Updated October 28, 2026.** This manual describes [public source revision 623303b](https://github.com/jackqiuai/cplus-cleaner/tree/623303bd82f9bdcb5d30a80c8f4fccb9a901452f). Screenshots illustrate the interface; capacities, application counts, and scan results depend on your computer.

[Download for Windows](https://github.com/jackqiuai/cplus-cleaner/releases) · [Source code](https://github.com/jackqiuai/cplus-cleaner) · [Report an issue](https://github.com/jackqiuai/cplus-cleaner/issues)

![CPlus Cleaner English home screen](https://raw.githubusercontent.com/jackqiuai/cplus-cleaner/main/docs/images/home-en.png)

## First use

1. Read [Download and Quick Start](https://github.com/jackqiuai/cplus-cleaner/wiki/Getting-Started-EN), then download the EXE or portable ZIP.
2. Start with a scan from the separate Drive Cleanup page. Review the categories before deleting anything.
3. Check the purpose of chat attachments and personal large files. Consider moving or compressing applications you still use.
4. Review each operation's results and records. Use the relevant feature's dedicated history when restoring supported operations.

> **Before you begin:** Cleanup and file deletion bypass the Recycle Bin. Chat Cleanup automatically selects all supported categories with a nonzero size, which can include pictures, videos, and received files. A completed Popup Blocker scan automatically enables some supported rules; adopting its completed home-screen scan result does the same. If you only want to inspect disk usage, deselect Popup Blocker on the home screen first.

## Complete contents

| Topic | What it covers |
| --- | --- |
| [Download and Quick Start](https://github.com/jackqiuai/cplus-cleaner/wiki/Getting-Started-EN) | Requirements, downloads, first launch, checksums |
| [Interface and Scanning](https://github.com/jackqiuai/cplus-cleaner/wiki/Interface-and-Scanning-EN) | Home screen, feature pages, statistics, cancellation |
| [Drive Cleanup](https://github.com/jackqiuai/cplus-cleaner/wiki/Disk-Cleanup-EN) | Scan scope, date filters, category selection, deletion |
| [Chat Cleanup](https://github.com/jackqiuai/cplus-cleaner/wiki/Chat-Cleanup-EN) | Eight clients, data folders, caches versus attachments |
| [Large File Mover](https://github.com/jackqiuai/cplus-cleaner/wiki/Large-Files-EN) | Finding, moving, deleting, and locating large files |
| [App Mover and Restore](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Mover-EN) | NTFS requirements, junctions, migration, restoration |
| [App Compression and Restore](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Compression-EN) | Transparent compression, allocated space, decompression |
| [Duplicate Cleanup](https://github.com/jackqiuai/cplus-cleaner/wiki/Duplicate-Files-EN) | SHA-256 comparison, retained copies, deletion |
| [Privacy Cleanup](https://github.com/jackqiuai/cplus-cleaner/wiki/Privacy-Cleanup-EN) | Windows traces, browser history, derived categories |
| [App Uninstaller](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Uninstaller-EN) | Individual/batch uninstall, publisher dialogs, leftovers |
| [Popup Blocker](https://github.com/jackqiuai/cplus-cleaner/wiki/Popup-Blocking-EN) | Automatic enabling, rule actions, switches, limitations |
| [System Management](https://github.com/jackqiuai/cplus-cleaner/wiki/System-Management-EN) | Recycle Bin, hibernation, virtual memory, component store |
| [Settings and Activity Log](https://github.com/jackqiuai/cplus-cleaner/wiki/Settings-and-Logs-EN) | Language, startup, scheduling, tray behavior, logs |
| [Backup, Recovery, Updates, and Removal](https://github.com/jackqiuai/cplus-cleaner/wiki/Backup-and-Recovery-EN) | Local data, recovery limits, portable-version maintenance |
| [FAQ and Troubleshooting](https://github.com/jackqiuai/cplus-cleaner/wiki/FAQ-EN) | Missing results, permissions, changed files, failures |
| [Running from Source and Reporting Issues](https://github.com/jackqiuai/cplus-cleaner/wiki/Developer-Guide-EN) | Source launch, building, issue template, licensing |

## Choose a feature for your task

| Goal | Feature | Main effect |
| --- | --- | --- |
| Remove temporary data you no longer need | Drive Cleanup | Deletes selected candidate files |
| Reduce chat-client storage | Chat Cleanup | Deletes selected supported caches or attachments |
| Relocate personal large files to another partition | Large File Mover | Changes their location; no junction at the original path |
| Relocate installed software to another NTFS partition | App Mover | Moves actual files and keeps access through an original-path junction |
| Reduce application storage without changing its path | App Compression | Applies Windows transparent compression; savings vary |
| Find multiple copies with identical contents | Duplicate Cleanup | Deletes selected copies while requiring at least one retained copy per group |
| Remove supported usage records | Privacy Cleanup | Deletes selected traces; not a whole-disk secure eraser |

Cleanup runs locally and does not require an account or cloud service. The packaged application does not require Python; running from source does.
