# Drive Cleanup

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Disk-Cleanup) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

Drive Cleanup organizes supported caches, temporary files, logs, and application remnants on the Windows system partition. The Chinese name refers to the C: drive, but the actual target is the partition containing Windows.

## Scan options

The default scan includes caches, temporary files, logs, system reports, and application caches. Backup-file scanning is initially off. Use the restore-defaults control to reset the scan categories.

Scan options determine what is searched. Checkboxes in the resulting categories determine what will be deleted. Finding a file is not the same as selecting it for deletion.

The time choices are **All time**, **Within 7 days**, **Within 30 days**, and **Within 180 days**. They filter by file modification time. **Within 7 days means candidates modified during the last seven days; it does not mean keeping recent files and deleting older ones.** A date filter cannot determine whether a file is important.

## Procedure

1. Open **Drive Cleanup**.
2. Choose scan categories and a time range; the default categories are a reasonable starting point.
3. Click **Scan** and wait for the category sizes to update.
4. Expand groups and inspect category selections. Deselect categories whose purpose you do not understand.
5. Check the selected size and click **Delete** only when you intend to remove those files.
6. Read completed, skipped, and failed results. Close applications holding files and rescan where appropriate.

Results are summarized by type rather than listing every candidate. Use Large File Mover, Duplicate Cleanup, or File Explorer when you need to inspect specific files.

## Scope and limits

- Operations act on the current scan's candidates and recheck paths, sizes, modification times, and file identities.
- Changed, inaccessible, or protected candidates can be skipped or reported as failed.
- System and installation directories are not deleted wholesale simply because they are large.
- Backups, personal traces, development build packages, and driver installation sources should not all be treated as disposable caches. Review the actual category and selection.
- Pagefiles, hibernation, the Recycle Bin, and the Windows component store are separate System Management operations and are not ordinary cleanup bytes.
- Complete Windows.old, update-download-cache, and Delivery Optimization cache cleanup are not implemented here. Component cleanup is not equivalent to deleting all Windows Update files.

## After cleanup

Successful candidates disappear and the results update. Locked or protected files may remain. Actual free-space changes may be smaller than the listed logical sizes. Applications may regenerate necessary caches later.

**File deletion is permanent and bypasses the Recycle Bin.** The Activity Log cannot restore contents. Deselect and separately back up any recovery files you still need.

Scheduled cleanup performs a fresh scan of default ordinary categories; it does not inherit this page's temporary selections. See [Settings and Activity Log](https://github.com/jackqiuai/cplus-cleaner/wiki/Settings-and-Logs-EN).
