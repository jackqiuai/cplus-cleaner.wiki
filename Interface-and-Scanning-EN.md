# Interface and Scanning

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Interface-and-Scanning) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

## Feature navigation

Use the left navigation to open a feature. The home screen provides eight scan cards: Drive Cleanup, Chat Cleanup, Large File Mover, Privacy Cleanup, App Compression, Popup Blocker, App Mover, and App Uninstaller. Duplicate Cleanup and System Management have separate entries.

This manual uses the English interface labels. Real application names, file paths, and some Windows messages may remain in their original language.

## Scan from the home screen

1. Select the feature cards for this scan. Home-screen features are initially selected; deselect Popup Blocker if you only want to inspect storage.
2. Click **Scan**. Features are scanned in sequence.
3. Watch the waiting/running states and read the sizes, counts, and diagnostic messages.
4. Open a feature's result, review its selection, and perform the desired operation from that page.
5. Rescan when you need fresh data. Later file operations still recheck paths and file identities.

Feature pages can adopt the current home-screen snapshot instead of repeating an expensive scan. A new scan or operation may invalidate older snapshots. Rescan if files have been modified, replaced, or moved.

## Scanning versus acting

| Situation | Current behavior |
| --- | --- |
| Scanning files, traces, applications, or migration/compression candidates | Collects information; does not automatically delete, move, compress, or uninstall those candidates |
| Opening Chat Cleanup | Refreshes disk information; does not start scanning |
| Opening App Mover or App Compression | Does not scan automatically; use the page's Scan button or the home scan |
| Opening App Uninstaller | May automatically read installed-application information; does not uninstall |
| First opening Popup Blocker | May start scanning; a completed scan enables some supported rules |
| Adopting a completed home-screen Popup Blocker result | Also enables supported rules; it is not an entirely passive preview |

See [Popup Blocker](https://github.com/jackqiuai/cplus-cleaner/wiki/Popup-Blocking-EN) for rule actions and how to stop blocking.

## Understand the numbers

| Value | Meaning |
| --- | --- |
| Home-screen cleanup total | Logical sizes of Drive Cleanup and Chat Cleanup candidates, deduplicated by path; not necessarily selected or successfully deletable |
| Chat total / selected size | All candidates versus the current selection; different partitions are reported separately |
| Large-file total | Size of discovered large files, not an assessment that they are junk |
| App Mover size | Eligible installation-directory candidates, counted separately |
| App Compression size | Directory statistics, not guaranteed savings; allocated size is measured after processing |
| Privacy records, popup rules, installed-app count | Counts, not bytes; they cannot be added to disk capacity |

Logical size may differ from allocated disk space. Compression, hard links, locked files, permissions, and changes after scanning can affect the actual result. Some privacy categories overlap, so their sum is not a count of distinct underlying records.

## Cancellation and partial results

Use the cancellation control for tasks that support it. A canceled scan can retain results already found. A read failure in one feature does not necessarily stop later scans. When the total work is unknown, a determinate percentage may not be available; a temporarily unchanged percentage alone does not prove a hang.

**Cancel is not Undo.** Deleted files do not return. Migration and compression may leave completed portions or records requiring attention. Wait for the task to settle, read each result, and follow [Backup and Recovery](https://github.com/jackqiuai/cplus-cleaner/wiki/Backup-and-Recovery-EN).
