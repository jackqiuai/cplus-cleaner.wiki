# App Mover and Restore

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Mover) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

App Mover relocates eligible installation directories from the system partition to another NTFS partition. It leaves a Windows **directory junction** at the original path, allowing access through that path while the actual files reside on the destination partition.

## Requirements

- Source and destination must be different NTFS partitions.
- The destination must have enough room for the application directory.
- Exit the application and related background processes before moving it. Do not restart them during the operation.
- Applications containing system services are excluded. System folders, shared components, and unsupported linked directories are protected as well.
- Some applications under Program Files need administrator privileges; elevation does not make every application eligible.

Start with a noncritical application and verify the workflow. For software with complex driver/service dependencies or unsupported relocation, prefer the publisher's installer or migration settings.

## Move an application

1. Open **App Mover** and click **Scan**. Opening the page alone does not start scanning.
2. Review names, installation paths, sizes, and blocked reasons. Results are not selected by default.
3. Select a small number of applications initially; confirm they work before proceeding further.
4. Choose a destination directory on another NTFS partition. Check its path and free space.
5. Click **Move** for the selection or a single application.
6. Wait for copying, complete content verification, and the original-path switch. Do not rearrange source or destination directories.
7. Read each result and launch the application from its original shortcut to verify it.

## What must remain afterward

| Location | Purpose | Handling |
| --- | --- | --- |
| Original installation path | Directory junction to the destination | Keep it; do not delete it as a redundant copy |
| Destination directory | Actual application files | Keep it available; do not disconnect or rename it |
| `%LOCALAPPDATA%\CCLEANNER\software-migrations.jsonl` | Local migration and restoration records | Keep it while restoration is needed |

Seeing a folder at the original path can be normal after a successful move. Deleting the target breaks the original path; deleting the junction can break access too. Application updates may replace directories or change layouts and affect later automatic restoration.

## Restore an application

1. Close the application and related background processes.
2. Ensure the original partition has space for the application's current data.
3. Open **App Mover → Move history**.
4. Select a valid record, verify both locations, and click **Restore selected application**.
5. Wait for copying, verification, and the original-path switch; read the result.
6. Launch from the original path to verify it. The destination copy remains after restoration; only organize it after confirming it is no longer in use.

Restoration copies the **current destination data** back. It does not roll the application back to the version present on migration day. It requires a valid local record and an original junction that still points to the recorded target.

If the original junction has changed, do not forcibly overwrite the path or recreate a junction by guesswork. Preserve records and files, check for updates/reinstallation/other migration tools, and report the problem.

## Partial failure or cancellation

Read the per-item status and inspect the recorded locations before deleting apparently duplicate folders. Migration has multiple stages, and cancellation does not undo everything already completed. Both the records and actual files determine what can be restored next.
