# Large File Mover

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Large-Files) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

This feature finds supported file types **larger than 30 MiB per file** on the system partition; the interface labels the threshold as 30MB. Categories include archives, installers, logs, video, audio, office documents, and temporary files. It is not an exhaustive list of every large file or type on the disk.

## Appropriate files

Use it for personal videos, archives, installers, and documents whose purpose you understand. Use [App Mover](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Mover-EN) for supported installed software rather than individually moving program files or dependent data.

Supported AppData locations may be scanned, but some system, installed-application, or running-process-related files are display-only. Directory exclusions also apply, so absence from results does not prove there are no large files.

## Move files

1. Open **Large File Mover** and click **Scan**.
2. Expand categories to inspect file names, sizes, and locations. Read protection reasons where shown.
3. Review checkboxes: eligible files are selected in current scan results. Deselect anything you do not want to move.
4. Use **Choose folder** to select a destination on another local partition.
5. Click **Move**, or use the corresponding category/file move action.
6. Wait for copying and verification. Open **Move history** to read source, destination, and status.
7. Open files from the destination and update shortcuts or application settings that depend on their old paths.

The destination must be on a different local partition with enough space. Network UNC destinations are unsupported. Existing target files are not overwritten; inspect them or choose a different destination.

The original directory structure is preserved below the destination root:

```text
Source:           C:\Users\Example\Downloads\movie.mp4
Destination root: D:\bigfiles
Actual target:    D:\bigfiles\C\Users\Example\Downloads\movie.mp4
```

These are fictional example paths.

## Move versus delete

A move copies to the destination, compares SHA-256 contents, rechecks the source's identity, and records the destination before removing the original. After success, the file is at the new location. **No junction or shortcut is created at the original path.**

Delete permanently removes selected files without using the Recycle Bin. Do not use deletion in place of moving. Category-level actions can affect all eligible files in that category; expand and inspect the scope first.

## Cancellation, failures, and moving back

Cancellation stops subsequent work; files already moved are not automatically returned. A batch can partly succeed. Check each record rather than assuming every item succeeded because the task ended.

**Move history currently has no one-click Restore button.** To move back, locate the destination in the record, verify its contents and available space at the original location, and copy it back with File Explorer. Confirm the copy before organizing remaining copies. Do not overwrite a newer file now occupying the original path.

If a record says copying completed but original removal is pending, check whether both files exist before deleting either copy.
