# Backup, Recovery, Updates, and Removal

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Backup-and-Recovery) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

## What can be restored?

| Operation | Recovery route | Important limit |
| --- | --- | --- |
| Drive/chat/duplicate/large-file deletion | No application-provided undo | Bypasses the Recycle Bin; requires a separate backup made beforehand |
| App migration | Move history → Restore selected application | Requires valid records, the expected junction, and actual destination data |
| App compression | Restore in the list or Compression history | Requires the complete manifest and files that pass checks; cannot recover deleted contents |
| Large-file move | Find the destination in history and manually copy back | No one-click restore and no junction at the old path |
| Privacy cleanup | No history-restore feature | Summaries do not contain the deleted history contents |
| Application uninstall | Usually reinstall and restore a separate backup | Publisher controls uninstall behavior; no universal undo |
| Disable hibernation | Restore hibernation | Allocates space again; does not recover an earlier system session |
| Empty Recycle Bin / component cleanup | No application-provided undo | Maintenance logs are not backups |
| Popup actions | Disable rules and reopen windows through their applications | Does not automatically reopen closed/hidden windows or terminated processes |

## Local data directory

Enter `%LOCALAPPDATA%\CCLEANNER\` in File Explorer's address bar to open the current Windows user's data directory.

| File or directory | Purpose |
| --- | --- |
| `settings.json` | Language, startup, scheduling, and tray preferences |
| `chat-paths.json` | Per-client data-folder overrides |
| `software-migration-settings.json` | App Mover destination settings |
| `software-migrations.jsonl` | App migration and restoration records |
| `bigfiles-settings.json` | Large-file destination settings |
| `bigfiles-history.jsonl` | Large-file source/destination/status history |
| `compression/` | Compression index and per-operation manifests; preserve the whole directory |
| `popup/` | Popup rule state, selections, and associated history |
| `operations.jsonl`, `system-actions.jsonl`, `activity.jsonl` | File, system, and application activity logs |

Files are created as features are used and may not all exist initially. The internal folder name remains for compatibility even when the displayed product name changes.

## Make a backup

1. Wait for all scans, moves, compression, deletion, and maintenance tasks to finish.
2. Use **Exit** from the application or tray menu to close the process completely.
3. Copy the entire `%LOCALAPPDATA%\CCLEANNER\` directory to a separate backup location. Note the date and application version.
4. Separately back up personal files, chat attachments, and important application data.
5. After App Mover migration, keep the actual destination files and original junction intact. Backing up CPlus Cleaner's records does not back up application files.

Backups may contain local paths, application information, and logs; do not publish them unredacted in an issue. Moving the EXE does not transfer this directory to another computer or account, and restoration records are not a cross-computer migration solution.

## Update the portable version

1. If changing the EXE location, disable startup in the old running version and save.
2. Wait for tasks to finish and exit the old process completely.
3. Back up local data, download the [new version](https://github.com/jackqiuai/cplus-cleaner/releases), and replace the EXE or extract the new portable package.
4. Keep the existing data directory, migrated application targets, and compression manifests. They are not obsolete-version junk.
5. Launch the new version and check settings/history. Reenable startup if its path changed and you still want it.

Do not replace the executable during file operations. If an old process is still resident, relaunching may simply activate the old window.

## Remove the portable version

1. Disable startup and scheduling in Settings and save.
2. Wait for tasks to finish and exit completely.
3. If you still want automatic migration/compression restoration, restore and verify first, or retain complete recovery records and actual files.
4. Delete only CPlus Cleaner's executable and portable-package files, avoiding personal files or migrated application destinations.
5. Delete `%LOCALAPPDATA%\CCLEANNER\` only after deciding you no longer need its settings, logs, or recovery data.

Removing CPlus Cleaner does not undo previous migration, compression, or system adjustments, and cannot recover deleted files.

## When an operation goes wrong

Preserve source, destination, temporary copies, and records. Read each actual result before making changes. Do not delete the data directory to start over or overwrite an installation directory that has changed. Records alone cannot reconstruct missing file contents or guarantee restoration.
