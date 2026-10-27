# Settings and Activity Log

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Settings-and-Logs) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

Open **Settings** from the application menu, change the options, and click **Save settings**. Wait for an active task to finish before saving.

## Options

| Option | Behavior | Initial default |
| --- | --- | --- |
| Language | Chinese / English; applies after saving. Names, paths, and native Windows messages may remain unchanged | Follows Windows display language; English on non-Chinese systems |
| Startup | Registers startup for the current user and can start in the background after sign-in | Off |
| Scheduled cleanup | Fresh daily scan and deletion of default ordinary Drive Cleanup categories | Off; initial time is 20:00 |
| Close to tray | The × button hides the window while the process stays running | Off |

Times use the Windows computer's local clock. The initial 20:00 value does not activate scheduling by itself; enable the option and save it.

## Scheduled cleanup

1. Enable scheduling and enter a 24-hour time such as `20:00`.
2. Click **Save settings**. Enable startup too if you want the program to run after Windows sign-in.
3. Enable close-to-tray if you want it to remain resident after closing the window, and check that it is still running.
4. At the scheduled time, it scans **all time** for default ordinary Drive Cleanup categories and deletes the default selected categories.
5. Read the Activity Log for task start, results, skips, or failures.

The timer does not inherit a manual page's date range or temporary checkboxes. It does not automatically run Chat Cleanup, migration, compression, uninstall, Privacy Cleanup, or system maintenance in sequence. Independently enabled functionality, such as Popup Blocker, can still run under its own settings.

The timer requires this application process to stay alive; it is not an independent Windows scheduled task. Complete exit prevents execution. Busy tasks defer cleanup. When enabling/starting after today's configured time, the next run is normally scheduled rather than immediately catching up on a missed cleanup. Manually stopping a scheduled run does not trigger another automatic attempt that day.

## Tray, closing, and exit

With close-to-tray enabled, × does not exit. Use **Exit** in the application or tray menu to terminate the process after file operations finish. Complete exit stops its timer and popup observation.

Before changing the EXE's location, disable startup in the version running at the old location and save. Enable it again at the new location if required, so the registered startup path does not point to an obsolete file.

## Activity Log

The separate **Activity Log** window shows recent summaries for cleanup, migration, compression, uninstall, system maintenance, and scheduled tasks. The visible recent-record list is not a statement that only those records exist in the underlying files.

For App Mover or App Compression restoration, use **Move history** or **Compression history** on the relevant page. The Activity Log has no universal undo button.

Deleting selected log records or clearing the log does not restore operations and does not delete separate migration/compression recovery records. Save relevant excerpts first if you need them for troubleshooting.

## Local data and privacy

```text
%LOCALAPPDATA%\CCLEANNER\
```

The internal directory name is retained for compatibility. File-operation logs may include usernames and local paths; redact them before sharing. Opening a feedback link launches a browser and does not automatically upload diagnostics. See [Backup and Recovery](https://github.com/jackqiuai/cplus-cleaner/wiki/Backup-and-Recovery-EN) for file purposes.
