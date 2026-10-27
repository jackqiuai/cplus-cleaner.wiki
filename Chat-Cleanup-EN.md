# Chat Cleanup

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Chat-Cleanup) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

Chat Cleanup groups supported clients and data categories on one page. It recognizes specific directory layouts, not every version of every listed client.

> **Review the selection first:** After scanning, every supported category with a nonzero size is selected automatically. Some WeChat and QQ categories contain pictures, videos, voice files, and received attachments that you may want to keep.

## Supported layouts

| Client | Recognized scope | Important boundary |
| --- | --- | --- |
| WeChat | Some cache, temporary, and attachment directories under traditional `WeChat Files` account `FileStorage` folders | Unknown newer `xwechat_files` layouts remain pending adaptation |
| QQ | Known traditional/NT image, video, voice, received-file, and some Chromium cache layouts | Attachments are not automatically disposable |
| WhatsApp | Explicit Chromium/WebView profile caches in older desktop layouts and supported Store packages | Native message/media storage is excluded; web apps do not use shared browser caches as a dedicated WhatsApp target |
| Telegram | Explicit `cache` and `media_cache` under `tdata/user_data` | Other `tdata` layouts are not automatically included |
| Discord | Supported variants' `Cache/Cache_Data`, `Code Cache`, and `GPUCache` | Only recognized cache layouts |
| Slack | Supported cache subdirectories under Roaming data | No whole-account-directory reset |
| Microsoft Teams | Explicit cache subdirectories in classic and supported Store layouts | No complete application-package reset |
| Signal | Explicit cache subdirectories under Roaming data | Account storage such as `sql` and `attachments.noindex` is excluded |

LINE, Viber, DingTalk, Feishu, and other unlisted clients are not integrated into this module. A pending-adaptation status does not mean the client has no data.

## Procedure

1. Save or export chat pictures, videos, voice files, and received documents you need.
2. Exit the clients you intend to clean, including their tray/background processes.
3. Open **Chat Cleanup** and click **Scan**. Opening the page alone does not scan.
4. Expand client groups and review category names and sizes. This page scans all time; it has no client filter or time-range dropdown.
5. Consider clicking **Deselect all**, then select only categories you intend to remove. Pay particular attention to WeChat and QQ media and received files.
6. Click **Delete**, wait, and read skipped-client and failure explanations.
7. Reopen the clients and check that the content you intended to retain is available.

## Set a data folder

Use **Set folder** in the relevant client group to choose its actual data root. Rescan afterward. Use **Restore automatic folder** to return to detection. Overrides are saved in `chat-paths.json`.

A custom root changes where scanning begins but does not bypass the subdirectory allowlist. It does not make the entire selected folder disposable or add support for unknown encrypted storage.

## Status and cleanup behavior

| Status | Interpretation |
| --- | --- |
| Installation or data not detected | No recognized source was found for the current user; check the client and data location |
| Directory layout pending adaptation | Software/data was found, but supported cleanup subdirectories could not be confirmed |
| Some folders inaccessible | Check existence and permissions and read the error details |
| Client running | The entire client's cleanup is skipped; the process is not forcibly terminated |
| Some candidates remain | Files may be locked, changed, or rejected by operation checks |

The module does not read or decrypt message contents and does not log out accounts or reset applications. Databases, keys, configurations, and backups are excluded by its rules. **Deleting supported attachments can still make corresponding locally stored pictures, videos, or received files unavailable in chats.** This is not a guarantee that all chat data is unaffected.

Total and selected capacities are separate. Data on another partition is not reported as freed C: space. Deletion bypasses the Recycle Bin, and logs do not provide content recovery.
