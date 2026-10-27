# FAQ and Troubleshooting

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/FAQ) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

## Downloads, startup, and interface

### Why is there no EXE in my ZIP?

Check that you downloaded `CPlusCleaner-windows-x64.zip`, not GitHub's automatically generated Source code archive. Published binaries are in the [release Assets](https://github.com/jackqiuai/cplus-cleaner/releases). Source archives need Python to run.

### Do I need to install Python for the EXE?

No. Only source execution needs Python 3.10+ and Tkinter. Automated builds and regression work use Python 3.13; this is not a claim that every Windows version has been tested on real hardware.

### Why is the application still running after I click ×?

Check close-to-tray settings. Use **Exit** from the application or tray menu to terminate it. Double-clicking again may only activate the existing instance.

### What should I do about a security warning or blocked launch?

Verify the official download source, version, and SHA-256. Record the exact warning and report it. Do not assume all warnings are false positives or disable your computer's security protection just to launch. A checksum match is not comprehensive behavior verification.

### Why are some names or paths still in another language?

The interface supports Chinese/English, but actual software names, file paths, matching identities, and native Windows messages can remain unchanged to preserve meaning and matching behavior.

## Scanning and deletion

### Does a zero scan result mean there is no disk usage?

Not necessarily. No supported rule may match, the layout may need adaptation, a folder may be missing, or access may fail. Read the status and scan explanation to distinguish no candidates from an incomplete read.

### Does Within 7 days delete files older than seven days?

No. Drive Cleanup currently interprets it as candidates modified within the last seven days. Do not use it to preserve recent files while removing older ones. Review each category's purpose independently.

### Why is less space freed than the scan showed?

Scans mainly measure logical size. Hard links, compression, locks, permissions, and later file changes affect actual free space. Migration and compression candidate sizes are separate and must not simply be added to deletable junk.

### Does Chat Cleanup delete messages?

It does not read/decrypt message contents and excludes account databases, keys, and other protected files by rule. However, supported WeChat/QQ attachment categories may include pictures, videos, and received files you need. Deleting them can make local chat attachments unavailable. Back up and select carefully; not all chat data is guaranteed unaffected.

### Why does a newer WeChat or WhatsApp client need adaptation?

Detecting software/data does not confirm its cache layout. Unknown newer WeChat layouts, some native WhatsApp storage, and web-app-specific caches may be unsupported. A manually selected root is not automatically treated as disposable.

### What does a changed-file warning mean?

Close the relevant application and scan again. Do not repeatedly use the old list or bypass checks by deleting files yourself. They may have been updated or replaced.

### Why can't I delete all duplicate copies?

Each duplicate group must retain at least one copy. Deselect one or use **Keep the first copy in each group**, then inspect the retained paths. Rescan if a retained copy has changed.

### Can I undo a file deletion?

File deletion bypasses the Recycle Bin and has no universal undo. Logs and migration/compression manifests do not contain deleted file contents. Check independent backups first and avoid unnecessary writes to the affected location.

## Migration and compression

### Why is an application missing from a candidate list?

App Mover mainly considers eligible system-partition installations and excludes applications containing system services. Compression has its own protected/unreadable/unsupported-directory checks. Check NTFS, permissions, links, and diagnostics; administrator privileges do not override all restrictions.

### The original folder remains after App Mover. Did it fail?

It may be the expected directory junction. Check the result, Move history, and destination. Do not delete the original junction or target. Use **Move history → Restore selected application** for restoration.

### Why does a target copy remain after restoration?

Restoration copies and verifies current target data back to the original location and keeps the destination copy. Verify the restored application and confirm that the target is no longer used before organizing it.

### Where is Restore in Large File Mover?

Its history currently shows locations/results without one-click restoration. Locate the target and manually copy back, avoiding newer files at the original path. Unlike App Mover, it leaves no junction.

### Compression was canceled or partly succeeded. What now?

Keep the entire `compression/` directory and use Compression history to inspect/restore. Canceling does not automatically decompress already processed files. An old manifest cannot forcibly restore files replaced by an application update.

## Background and system features

### Why did Popup Blocker start blocking after a scan?

Completed scans enable available close/hide rules by default; adopting home-screen results does too. Use **Disable all** on the popup page. Check switches again after a full rescan. The scan does not newly select terminate-process rules.

### Why didn't a hidden window return when I disabled blocking?

Disabling rules does not reverse previous actions. Reopen windows through the application's normal controls. Closed windows and terminated tasks are not automatically restored either.

### Does scheduled cleanup run after I exit?

No. It depends on the application running or residing in the tray; it is not an independent scheduled task. Busy work defers execution, and enabling/starting does not immediately catch up on a past scheduled time.

### Does disabling hibernation affect Fast Startup?

Yes. It removes the hibernation file and disables the required support. Use System Management to restore hibernation when needed, allowing it to allocate space again.

### Does clearing Activity Log remove recovery records?

The log window clears operation logs, not separate migration/compression recovery data. Deleting the entire local data directory yourself removes those records, so back up or restore first.

## Submit useful diagnostic information

Record the version, feature, exact error, steps, and outcome. Redact usernames, private paths, and account data from logs/screenshots. Use the [issue template](https://github.com/jackqiuai/cplus-cleaner/wiki/Developer-Guide-EN); do not upload the entire user-data directory.
