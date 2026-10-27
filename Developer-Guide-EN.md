# Running from Source and Reporting Issues

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Developer-Guide) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

Most users can run the packaged EXE. This page is for running, inspecting, or modifying source code.

## Run from source

1. Obtain the [complete project source](https://github.com/jackqiuai/cplus-cleaner).
2. Install Python 3.10 or later with Tcl/Tk and IDLE included.
3. Keep `app.py`, `start.bat`, `cplus_cleaner/`, `assets/`, `rules/`, `locales/`, and supporting files together. The launcher alone is not a complete application.
4. Double-click `start.bat` in the source root, or run:

```powershell
python app.py
```

The runtime uses Python's standard library and Tkinter, without third-party runtime packages. Executable-building dependencies are separate; see the [build guide](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/BUILDING.md).

Read-only source/resource integrity check:

```powershell
python tools/verify_source_tree.py
```

This check does not clean user files. After changing source or resources, follow the repository's [contribution guide](https://github.com/jackqiuai/cplus-cleaner/blob/main/CONTRIBUTING.md) to refresh and validate the inventory.

- [Windows build guide](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/BUILDING.md)
- [Complete source layout](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/SOURCE_LAYOUT.md)
- [Python module guide](https://github.com/jackqiuai/cplus-cleaner/blob/main/docs/MODULES.md)
- [English project overview](https://github.com/jackqiuai/cplus-cleaner/blob/main/README.md)

## Testing and compatibility scope

Regression suite entry point:

```powershell
python -m unittest discover -s tests -v
```

Tests include Windows/Tk workflows and isolated file-operation fixtures. Junction, hard-link, and compression cases need compatible filesystem capabilities and permissions. Run GUI tests serially. Never point test inputs at real user files, installed applications, or chat data. Preparing and publishing this manual did not perform real cleanup, application migration, or system maintenance.

Supporting a layout or passing a fixture test does not establish real-installation compatibility with every client/Windows version. Proposals for new rules should identify disposable data, must-preserve files, exact client versions, and directory layouts. Size alone is not evidence that a folder can be deleted.

## Report an issue

Search [existing issues](https://github.com/jackqiuai/cplus-cleaner/issues) first. English and Chinese reports are welcome. Suggested template:

```text
Title: Feature + brief symptom

CPlus Cleaner version:
Windows version and architecture:
Interface language:
EXE / portable ZIP / running from source:
Running as administrator:
Affected application and client version, if applicable:
Source/destination filesystem, for migration/compression:

Steps to reproduce:
1.
2.
3.

Expected result:
Actual result:
Exact error or redacted screenshot:
Was a task canceled, software updated, or a directory changed?
```

Replace personal paths with fictional examples such as `C:\Users\Example\...`. Do not upload chat databases, browsing history, tokens, complete personal folders, or unreviewed logs. For potentially exploitable security issues, check whether private vulnerability reporting is available rather than exposing sensitive details in a public issue.

## Manual scope and maintenance

This manual describes the public code reviewed on October 28, 2026 and application version 1.1.0. Update the relevant Wiki chapter whenever behavior changes, especially default selections, automatic enabling, deletion boundaries, recovery data, and client layout support.

Screenshots are public repository assets. They illustrate layout rather than promise specific results. Do not present unverified system/client coverage as a compatibility guarantee.

## Licensing and third-party content

Original code and documentation use the [MIT License](https://github.com/jackqiuai/cplus-cleaner/blob/main/LICENSE); retain copyright and license notices when redistributing. Third-party assets and rule data keep their applicable rights and do not automatically become MIT-licensed. See the [asset documentation](https://github.com/jackqiuai/cplus-cleaner/blob/main/assets/README.md).

The project is not affiliated with Microsoft, Tencent, Huorong, or other referenced vendors. Product names identify supported or discussed software.
