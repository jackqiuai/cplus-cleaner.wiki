# App Uninstaller

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Uninstaller) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

App Uninstaller reads Windows uninstall registrations and launches the publisher's registered uninstaller. It is not a universal forced-removal tool and does not guarantee discovery of every portable program, Store application, or unregistered installation.

## Uninstall one or more applications

1. Exit the applications you intend to remove and save configurations/data you need.
2. Open **App Uninstaller**, wait for its installed-application scan, or run a new scan.
3. Search by application name and check identity and installation information. Results are not selected by default.
4. Use a row's uninstall action for one application, or select applications and click **Uninstall selected**.
5. Complete each publisher's uninstall interface in sequence and handle UAC when required.
6. Read the result. If a leftovers panel appears, inspect the paths before choosing **Delete leftovers** or skipping them.

Batch uninstall is not necessarily silent. Publishers may ask for confirmation, application closure, data retention, or a restart. The header's select-all control applies to the current search results. Rescanning clears the previous selection.

## Interpret the result

| Situation | Interpretation |
| --- | --- |
| Uninstaller or corresponding registration disappears | Can be treated as successful uninstall, followed by supported leftover checks |
| Uninstaller exits but installation information remains | May need rescanning; an exit code alone is not proof of removal |
| Elevated uninstaller starts | Waiting for all elevated descendants has limitations; installed state is still checked |
| Application is absent from the list | A valid registration/path may be missing, or the installation may be unsupported |

Sizes mainly come from installation-directory measurements. Multiple entries can share one directory, so totals may overlap and do not promise the space an uninstall will release.

## Leftovers

The leftovers scan checks supported related directories, Start-menu entries, and exact registry locations, then displays candidate paths. It does not declare all similarly named content on the computer disposable or guarantee exhaustive cleanup.

Check for settings, shared data, or personal files you still need. Skip uncertain items; closing the leftovers panel also skips them and continues the batch.

There is no universal uninstall undo. Recovery generally requires reinstalling and restoring your own backups. The publisher controls what its uninstaller removes, and leftover deletion does not provide file-content recovery.
