# Privacy Cleanup

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Privacy-Cleanup) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

Privacy Cleanup organizes supported Windows usage traces, Xunlei/Thunder download history, and Chrome/Edge history. It reports record counts rather than database-file sizes.

## Categories

| Group | Contents | Boundary |
| --- | --- | --- |
| Windows usage traces | Run commands, recent files, extension records, recent application activity, Registry Editor's last location, and related supported traces | Current-user supported records only; the Start-menu item opens a view and is not counted as deletable records |
| Application usage traces | Supported Xunlei/Thunder download-task history | Not every download application is supported |
| Browser records | Chrome and Edge browsing/download history in supported default profiles | Coverage of multiple profiles, Firefox, QQ Browser, and Sogou Browser is not guaranteed |
| High-risk privacy categories | Document-related download traces and shopping traces | Derived from browser history, not a disk-content security scan |

The document category classifies download-history entries by document extension, such as `.docx`, `.pdf`, and `.xlsx`. It does not read all documents on disk or detect sensitive wording. Shopping traces match supported shopping domains in history, not account orders or payment information.

## Procedure

1. Confirm you no longer need the selected history. Exit Chrome, Edge, and Xunlei/Thunder, including related background processes.
2. Open **Privacy Cleanup** and scan. The scan covers all time.
3. Review groups and record counts. Deletable categories are initially selected; deselect individual items or entire groups as needed.
4. Open the scan-details explanation to distinguish missing data from read failures and unsupported sources.
5. Check the selection, click **Delete**, and read completed counts and preservation reasons.

Cleanup removes selected history entries and necessary related records. It does not thereby delete downloaded files, documents, bookmarks, passwords, or cookies. The Start-menu view action opens recent items; it is not automatic cleanup.

## Overlapping counts

A shopping URL can appear both in Chrome browsing history and the shopping category. A document download can also appear in a derived document category. The interface keeps these category counts, while cleanup deduplicates underlying records and updates affected categories.

Do not interpret summed categories as distinct records or convert record counts into releasable bytes.

## Cancellation, failures, and limits

Browser or Thunder records remain when the corresponding application is running, with a reason reported. New or changed records are not forcibly removed using an old snapshot. Browser changes use per-database transactions; registry changes are applied value by value, so cancellation may leave completed changes in place.

This is not whole-disk secure erasure. It does not guarantee removal of traces held by other applications, cloud synchronization, backups, or recoverable disk data. There is no one-click history restoration.

This module's activity summaries record counts and results rather than URLs, titles, Run commands, or download paths. Other file-operation logs may contain local paths. Inspect and redact anything you share.
