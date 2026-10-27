# Popup Blocker

**English** · [简体中文](https://github.com/jackqiuai/cplus-cleaner/wiki/Popup-Blocking) · [Manual home](https://github.com/jackqiuai/cplus-cleaner/wiki/Home-EN)

Popup Blocker matches specific application windows against adapted rules and performs the specified action. It is not a general browser ad filter and cannot guarantee blocking every advertisement or popup.

## Default behavior: scanning can enable blocking

**The first visit may start a scan. Completing a scan enables detected application groups and available close, hide, and close-and-hide rules. If any rules are selected, global blocking is enabled.** Adopting a completed home-screen result uses this policy too.

A complete rescan can enable those rules again, so recheck switches after rescanning even if you previously disabled some manually. A scan does not newly select terminate-process rules, but previously selected ones may remain selected.

If you only want disk-usage information, deselect Popup Blocker on the home screen. Opening this page or completing its scan is not necessarily a state-neutral preview.

## Controls

1. Open **Popup Blocker**, wait for scanning, and read the detected application groups.
2. Expand a group and inspect each rule's name and action.
3. Use individual switches for specific rules and a group switch for an application group.
4. Use **Disable all** to stop current blocking and check the resulting state.
5. To enable blocking, use **Block all** or the relevant group/rule switches, then review the selection.
6. Read history and counters to confirm the behavior matches your intent.

Bulk/group enabling prefers available close rules. A group without suitable close rules can use hide or combined actions; bulk enabling does not newly select terminate-process rules. Rule switches are temporarily disabled during scanning.

## Actions and consequences

| Action | Effect | Consideration |
| --- | --- | --- |
| Close | Sends a close request to a matching window | The application may reject or delay it |
| Hide | Hides the matching window | Its process can continue running |
| Close and hide | Requests closing, then attempts hiding if window identity still matches | A background process can remain |
| Terminate process | Ends the rule-matched process | Other windows and unsaved work in the same process can be affected; choose these rules individually with care |

The current interface has no separate action-permission confirmation dialogs for hiding, combined actions, or process termination. Do not rely on another prompt to explain a rule's consequence.

**Disabling blocking does not reverse actions already performed.** Closed windows and terminated processes are not automatically reopened, and hidden windows do not automatically become visible when you deselect a rule. Reopen needed windows using the application's normal controls.

## Coverage and counters

The current module uses adapted Huorong-sourced rule data with independently implemented detection/actions. Huorong does not need to be installed, its engine is not loaded, and no vendor affiliation is implied.

Only detected groups containing supported rules are listed. Unknown installation paths, incompletely understood matching conditions, missing interfaces, or insufficient permissions do not fall back to broad matching. The rule-library count is not your computer's available-rule or successful-block count.

After issuing an action, the program waits for the original window to disappear, become hidden, or change identity before incrementing a counter. A short delay is not necessarily a UI fault. Blocking requires the program to keep running; it stops when you exit completely.

If a normal window is affected, disable the relevant rule or all blocking. Record the application version, rule, action, and reproduction steps, then [report it](https://github.com/jackqiuai/cplus-cleaner/issues).
