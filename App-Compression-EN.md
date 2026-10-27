# App Compression and Restore

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/App-Compression) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

App Compression uses Windows transparent compression for eligible installation files. Files remain at their original paths and Windows handles normal access. This does not create a ZIP archive or migrate an application.

## Eligibility and expected results

The installation directory must be on NTFS and fully inspectable. System folders, shared components, this application's own/runtime directories, unsupported links, and shared hard-linked files are protected. Some installation locations require administrator privileges.

Savings depend on file contents. Already compressed resources and media may save little space. Startup, updating, and runtime behavior can vary by application; compatibility with every application or a fixed compression ratio is not guaranteed.

## Procedure

1. Exit the application you plan to compress so it does not update or write files during the operation.
2. Open **App Compression** and click **Scan**. Opening the page alone does not scan.
3. Review names, paths, and original sizes. Search by name if needed. Results are not selected by default.
4. Select one or a few applications and use **Compress**, or use a single-row action.
5. Wait for completion and review the measured compressed size and per-application result.
6. Launch the application to verify it. Use **Restore** when you want to return supported files to an uncompressed state.

Compressed size is measured after processing; the interface does not promise a saving in advance. After a rescan, applications with an existing record and remaining compressed state may be managed from **Compression history**.

## Cancellation and partial completion

Progress identifies the current application, batch position, and processed file count. Cancel stops the compression task created by CPlus Cleaner, not the application's own process. Some files already processed may remain compressed.

After cancellation or failure, inspect **Compression history** and restore as needed. Do not delete records just because the task was interrupted, and do not treat an exit code or progress indicator as proof that every file succeeded.

## Restore

1. Close the application and ensure sufficient free space.
2. Use **Restore** in the list or open **Compression history** and restore the relevant record.
3. Wait and read the final status, including skipped or failed files.
4. Preserve recovery records and files when anything remains incomplete; resolve the reported cause before retrying.

Restoration rechecks directory and file identities. Updates, replaced files, and files created after the original snapshot may not belong to that record's restore scope; the old manifest does not forcibly overwrite them.

## Preserve the recovery data

```text
%LOCALAPPDATA%\CCLEANNER\compression\
  records.json
  Per-operation manifest files
```

Keep the entire `compression` directory, not only `records.json`. The manifest is written before file modifications; failure to save it prevents compression from proceeding. **A recovery manifest is not a backup of file contents.** It cannot recover deleted/damaged program files or restore a previous application version.
