# System Management

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/System-Management) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

This page separately manages Windows-controlled system items. They are not included in ordinary cache-cleanup totals. Refresh their status before choosing an available operation.

| Item | Operations | Effect |
| --- | --- | --- |
| System-partition Recycle Bin | Empty Recycle Bin | Permanently removes all its items; they can no longer be restored from the bin |
| Hibernation file | Disable/restore hibernation | Disabling removes the hibernation file and disables hibernation and Fast Startup; restoring allocates space again |
| Virtual memory | Open virtual-memory settings | Opens Windows configuration for manual changes; does not directly delete `pagefile.sys` |
| Application swap file | Display usage/status | No direct deletion action is provided |
| Windows updates and component store | Component analysis/cleanup | Uses Windows DISM to analyze or clean superseded components |

## Recommended sequence

1. Save your work, open **System Management**, and refresh.
2. Read capacities, status, and available operations. Unknown or pending values do not mean zero usage.
3. Analyze the component store before deciding to clean it; read the output and Windows recommendations.
4. Read the selected operation's explanation. Emptying the bin, changing hibernation, and component cleanup require confirmation in the application.
5. Handle UAC if needed and wait for completion. Refresh afterward; if Windows explicitly requires a restart, save work and follow that instruction.

## Recycle Bin

Use Windows Recycle Bin to check for items you want to restore before emptying it. This action targets the system partition, not every disk. It also differs from regular cleanup, whose deletions already bypass the bin.

## Hibernation and Fast Startup

Decide whether you still need hibernation, especially on a laptop. Disabling it also affects Fast Startup; this is more than removing an unused file. Restoring hibernation reenables the required support and uses disk space again.

## Virtual memory and swap file

Do not manually delete `pagefile.sys` or `swapfile.sys` as ordinary junk. Virtual-memory configuration affects behavior when RAM is insufficient. CPlus Cleaner opens Windows settings; applying changes may require administrator privileges and a restart.

## Component-store analysis and cleanup

Analysis is read-only, may request administrator privileges, and can take time. Cleanup is an actual maintenance operation that removes superseded components and may affect rollback to older components. CPlus Cleaner provides no undo for it.

The component store can involve hard links. File Explorer's apparent WinSxS size is not a reliable statement of reclaimable capacity. DISM component cleanup does not empty the Windows Update download cache or promise deletion of all old update files.

Wait for the Windows tool to finish and inspect its output and status. Preserve errors for troubleshooting rather than manually deleting system directories to complete a failed operation.
