# Duplicate Cleanup

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Duplicate-Files) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

Duplicate Cleanup finds identical contents under a selected directory by comparing file sizes and full-content SHA-256 hashes. Matching names alone do not make files duplicates.

## Procedure

1. Open **Duplicate Cleanup**. Use **Choose folder** or enter the scan path. The initial folder is the user's Downloads directory.
2. Click **Scan** and wait for duplicate groups. Nothing is selected for deletion by default.
3. Review every file's path and decide which location to retain.
4. Select unwanted copies manually, or use **Keep the first copy in each group** and then review each retained location.
5. Select a row and use **Open location** when you need to inspect it.
6. After ensuring at least one copy remains per group, click **Delete** and read the results.

The first copy means its position in the current results. It is not guaranteed to be the newest, best, or most useful location. Two projects may legitimately need identical resources at different paths even though their contents match.

## Retained-copy protection

Selecting every copy in a group prevents deletion. Deselect at least one copy. Before deleting, the program also revalidates the retained file's identity and hash; if it has changed, rescan.

**Select all** does not bypass this check. For synchronized, backup, or actively used folders, first consider whether removing copies can affect synchronization or path dependencies.

## Cancellation and results

A canceled scan can retain groups already found. Canceling deletion does not bring back copies already removed. **Deletion is permanent and bypasses the Recycle Bin.** There is no duplicate-file undo or file-content backup feature.

If the retained copy or a scanned file has changed, rescan and review the current files rather than retrying stale results.
