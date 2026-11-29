# TaskMOTH 🦋

**A modern Android task and project manager, designed for everyday planning and demanding work.**

TaskMOTH brings lists, tasks, subtasks, reminders, priorities and ownership together in a compact, flexible interface. The app is being developed and tested especially for the **Samsung Galaxy Z Fold 7** and the **Unihertz Titan 2 Elite**.

> **Status:** Active Android beta development. Latest user-tested build: **18.17.1** (28 November 2026). Public beta APKs are available in [GitHub Releases](https://github.com/gerrymoth/TaskMOTH/releases). This is not yet a production release.

## 📱 Screenshots

Explore TaskMOTH's features, light and dark appearance, and foldable layouts. **Click any screenshot to view it full size.**

### TaskMOTH Features

| | | |
|:---:|:---:|:---:|
| <a href="screenshots/Groups%20View.jpg"><img src="screenshots/Groups%20View.jpg" alt="TaskMOTH LIST groups overview" width="245"></a> | <a href="screenshots/Tasks%20View.jpg"><img src="screenshots/Tasks%20View.jpg" alt="TaskMOTH Main task list" width="245"></a> | <a href="screenshots/Task%20Details.jpg"><img src="screenshots/Task%20Details.jpg" alt="TaskMOTH Task Details and subtasks" width="245"></a> |
| **Groups View** | **Tasks View** | **Task Details** |
| <a href="screenshots/My%20Week.jpg"><img src="screenshots/My%20Week.jpg" alt="TaskMOTH My Week smart list" width="245"></a> | <a href="screenshots/All%20Tasks%20Filters.jpg"><img src="screenshots/All%20Tasks%20Filters.jpg" alt="TaskMOTH All Tasks filters" width="245"></a> |   |
| **My Week** | **All Tasks Filters** |   |

### Fold 7 & Appearance

| | | |
|:---:|:---:|:---:|
| <a href="https://raw.githubusercontent.com/gerrymoth/TaskMOTH/main/screenshots/Light%20Mode%20Fold%20Phone.jpg?version=d95a472f977c95273285b7ba28e0c59a29ec3f65"><img src="screenshots/Light%20Mode%20Fold%20Phone.jpg" alt="TaskMOTH Fold 7 light mode" width="245"></a> | <a href="screenshots/Dark%20Mode%20Fold%20Phone.jpg"><img src="screenshots/Dark%20Mode%20Fold%20Phone.jpg" alt="TaskMOTH Fold 7 dark mode" width="245"></a> |   |
| **Fold 7 — Light Mode** | **Fold 7 — Dark Mode** |   |
| <a href="https://raw.githubusercontent.com/gerrymoth/TaskMOTH/main/screenshots/Light%20Mode.jpg?version=8d851881373fc255c011cca613dce9e80e88b7c1"><img src="screenshots/Light%20Mode.jpg" alt="TaskMOTH Light Mode appearance" width="245"></a> | <a href="screenshots/Dark%20Mode.jpg"><img src="screenshots/Dark%20Mode.jpg" alt="TaskMOTH Dark Mode appearance" width="245"></a> |   |
| **Light Mode** | **Dark Mode** |   |

### Settings & Updates

| | | |
|:---:|:---:|:---:|
| <a href="screenshots/Settings.jpg"><img src="screenshots/Settings.jpg" alt="TaskMOTH Settings" width="245"></a> | <a href="screenshots/Settings%20Update.jpg"><img src="screenshots/Settings%20Update.jpg" alt="TaskMOTH Updates settings" width="245"></a> | <a href="screenshots/Check%20for%20Updates.jpg"><img src="screenshots/Check%20for%20Updates.jpg" alt="TaskMOTH Check for Updates screen" width="245"></a> |
| **Settings** | **Settings → Updates** | **Check for Updates** |

## Features

### Tasks and projects
- Organise tasks into custom **LISTS**, with LIST groups/folders and coloured LIST identities.
- Create, edit, complete, star, move and delete tasks; manage nested **Subtasks**.
- Drag and drop tasks, subtasks, LISTS and groups; reorder Task Owners.
- Use **INBOX**, **My Day**, **My Week**, **All Tasks** and **Starred** smart views.
- Search and filter tasks, with compact status information in LIST View.
- Track **Start Date**, **Due Date**, **Expected Date**, **Completed Date**, **Status** and **Priority**.
- Set local reminders, add descriptions, and record timestamped Comments and change History.
- Assign **Task Owners** with initials badges and reusable Owner entries.
- Expand/collapse completed tasks and subtasks and the Task Details Subtasks section.

### Project management with Advanced fields and History

TaskMOTH is designed to help you follow work from initial planning through delivery—not just maintain a to-do list. Use a **GROUP** for a project or programme, **LISTS** for workstreams, and individual tasks and subtasks for the work to be completed. A task's **Description**, **Task Owner**, **Comments**, **Advanced** fields and **History** give you a lightweight record of who is responsible, what needs doing, important dates and what has changed.

#### Task Details → Advanced: what each field means

| Field | How to use it in a project |
| --- | --- |
| **Start Date** | Planned or actual start of the work. Setting Status to **IN PROGRESS** records the current date as the Start Date; a manually set start date is a plan and does not itself start the task. |
| **Status** | Track progress through **NOT STARTED**, **IN PROGRESS**, **COMPLETED** and **CANCELLED**. Completing a task records its Completed Date. |
| **Priority** | Identify urgency: **LOW** = neutral outlined flag, **MEDIUM** = amber, **HIGH** = red. |
| **Due Date** | The original deadline or commitment. Use it for My Day / My Week scheduling and overdue tracking. |
| **Reminder** | Set an Android reminder so an upcoming action or deadline isn't missed. |
| **Expected Date** | The current forecast or target date. Compare this against the Due Date to see whether the plan has changed. |
| **Completed Date** | Records when the task was completed, helping you review actual delivery against the planned dates. |
| **Task Owner** | Assign a company, individual, or company/person combination to show who owns the work. |

**Date interpretation:** In a task's compact date summary, TaskMOTH shows one date. If Due Date and Expected Date match, it shows the **Due Date in a neutral colour** until overdue. If Expected Date differs, the **Expected Date is amber** while today/future, or **red** after it passes on an unfinished task. An overdue Due Date is also **red**. These meanings are independent of the app's colour theme. Task Details → Advanced displays dates with the year, for example **Sat 28 Nov 2026**.

#### Task Details → History: a change trail

**History** records timestamped changes to Advanced information, such as Status, Priority, Start Date, Due Date, Expected Date, Completed Date and Reminder. Entries display the **previous value → new value**, so you can revisit when a plan changed. **Comments** are a separate place to record decisions, progress notes and updates in your own words.

Example of a project task:

1. Create a task in a `Site Delivery` LIST with **Due Date: 15 Dec 2026**, **Expected Date: 15 Dec 2026**, **Status: NOT STARTED** and a responsible **Task Owner**.
2. If the forecast moves to **20 Dec 2026**, update Expected Date. The changed forecast is highlighted amber while still ahead; History records the old and new values.
3. When work begins, set **IN PROGRESS**. When finished, set **COMPLETED** to retain a completion record.
4. Use the History entries together with timestamped Comments to explain what changed, when, and why.

This can support project check-ins, outstanding-action reviews, chasing dependencies, and a simple audit trail of delivery dates and responsibilities. **TaskMOTH is a local-first task manager**, not a replacement for a multi-user enterprise project system: account-based cloud synchronisation and collaboration are still planned.

**In development for Build 18.18.1:** recording a move from one LIST to another as a timestamped History entry (for example, `LIST: Design → Delivery`). This enhancement is **not part of the currently user-tested 18.17.1 release** and remains subject to testing.

### Designed for different screens
- Responsive layouts for folded and unfolded phones, portrait and landscape.
- **Resizable two-panel layout** on the unfolded Fold 7: drag the divider to set LISTS-panel width.
- Remembers the chosen panel width and restores the previous LIST/Task Details location when returning to the app.
- Physical-keyboard support and keyboard-aware editing on the Unihertz Titan 2 Elite.
- Configurable Light/Dark/Follow System appearance and display preferences.

### Data and backups
- Local-first task storage; **no account or cloud connection required** for the current Android app.
- Manual backup/restore and configurable backup settings.
- In-app **Settings → Updates** checks official GitHub beta releases, shows release notes, downloads and verifies APKs, and opens Android's installer with your approval.
- Existing lists and tasks were preserved during user-tested in-app upgrades on Fold 7 and Unihertz; make an independent backup before installing any beta.

## ⚙️ Settings guide

Open **Settings** using the gear icon. The Settings screen groups TaskMOTH's preferences, backups and maintenance tools into seven areas. Some of the options shown below belong to **Build 18.18.1 (in development)** and are **not yet confirmed in the publicly tested 18.17.1 APK**.

| Settings area | What it does |
| --- | --- |
| **Themes & Colours** | Choose Light, Dark or Follow System appearance. **In development (18.18.1):** select one of eight app colour themes (Red, Blue, Green, Purple, Orange, Teal, Slate, Pink) and assign a colour to each LIST. Colours help identify LISTS; urgency colours for priority flags and dates remain independent of the selected theme. |
| **Smart Lists** | Show or hide built-in navigation views such as My Day, My Week, All Tasks, Starred and Inbox. Hiding a shortcut does **not** delete its underlying tasks. |
| **Display** | Adjust screen orientation, status-bar visibility and physical-keyboard behaviour. **In development (18.18.1):** select device layout (Automatic, Standard phone, Foldable phone or Physical keyboard phone), manage separate folded/unfolded status-bar preferences on Fold 7, and optionally lock only the folded cover screen to portrait. |
| **Backup & Restore** | Choose a backup folder, back up data manually, and restore from an exported backup. Configure automatic backup **Off / Daily / Weekly** and retention (**last 7 / last 30 / keep all**). Android may delay scheduled jobs; they do not run at an exact guaranteed time. |
| **Updates** | Check GitHub for newer TaskMOTH beta releases, review release notes and initiate a verified APK download and Android installation. You approve installation; TaskMOTH does not silently install updates. |
| **Data Management** | Deliberately reset local TaskMOTH data, including LISTS, tasks, comments and History, with a separate confirmation step. Back up first; a reset cannot be undone without a suitable backup. |
| **About** | View the installed app version and build number. **In development (18.18.1):** creator credit (**Gerry Moth / @gerrymoth**), a tappable link to the [public TaskMOTH GitHub repository](https://github.com/gerrymoth/TaskMOTH), an expanded What's New section and collapsible Previous Updates history. |

### Important data and display rules

- **Full-app restore replaces the current data**, rather than merging the selected backup into existing LISTS. Selective GROUP/LIST export and **Add to Existing** import are planned separately and must not be confused with full restore.
- **Backups are stored in a folder you select.** If using automatic backup, check that Android still grants access to that folder. Only TaskMOTH-created backup files in that location are eligible for its retention cleanup.
- **Full screen** hides the Android status bar. **Show status bar** keeps Android time, signal and battery icons visible. Neither setting should obscure the TaskMOTH header, back arrow or Settings gear.
- **Physical keyboard mode** helps avoid unnecessary on-screen keyboard popups on devices such as the Unihertz Titan 2 Elite.
- **Theme colours are decorative, not status indicators.** High priority stays red, medium priority stays amber; an unchanged non-overdue Due Date remains neutral.

**Availability:** This guide combines existing Settings behaviour with the newer **18.18.1 development design** shown in current screenshots. Refer to [GitHub Releases](https://github.com/gerrymoth/TaskMOTH/releases) for the latest available APK; new behaviour is not considered released until device testing and publication are complete.

## Current development status

**Build 18.17.1:** user-tested in-app GitHub update checks, download and installation on Fold 7 and Unihertz Titan 2 Elite, with existing lists and tasks preserved. **18.16.3** fixed Unihertz date/reminder picker keyboard obstruction; **18.16.2** added user-confirmed resizable unfolded split view and navigation-location restoration. Additional features remain subject to beta testing.

## Roadmap (planned, not yet available)

- **Build 18.18 — Full App Themes & Colours:** Eight selectable colour families, coordinated app-wide colours, Light/Dark/Follow System modes and individual LIST colours.
- **Build 18.18.3 (in development, not released) — Task drag feedback:** Task View drag-and-drop gains lifted selection highlighting and a live preview that shifts neighbouring tasks, following the existing subtask drag interaction. Consistent drag feedback is a design standard for future MOTH apps; other drag surfaces are not yet all updated.
- **Build 18.19 — Home Screen Widgets:** Resizable, interactive widgets for LISTS, LIST groups, My Day, My Week and other smart views, with task completion and tap-to-open actions.
- **TaskMOTH website** featuring screenshots, product information and an eventual task-management web app.
- **Account-based cloud sync** across Android devices and the browser, with offline operation and conflict resolution.
- Secure user sign-in and synchronized LISTS, tasks, subtasks, Owners and settings.
- Reusable **templates** for projects and task collections.
- Further polish for calendar and Google Tasks integration, attachments, and collaboration/assignment workflows.
- Wider device compatibility testing, accessibility, performance and release automation.

Roadmap priorities and details may change as the app evolves.

## Beta downloads and installation

[Download the latest TaskMOTH beta from GitHub Releases](https://github.com/gerrymoth/TaskMOTH/releases).

The current user-tested release is **[TaskMOTH Beta 18.17.1](https://github.com/gerrymoth/TaskMOTH/releases/tag/v18.17.1)**. Download the attached `app-release.apk` or, if you already have a compatible signed build installed, use **Settings → Updates** to check for new releases. Download only official attached APKs. Make a backup of your TaskMOTH data before testing updates; do not uninstall an existing build to fix a signature mismatch unless your data is safely backed up.

## Help test TaskMOTH

Please report the **app build number, phone model, Android version, steps to reproduce, expected behaviour and actual behaviour**. On foldables, specify folded/unfolded and portrait/landscape; on keyboard phones, specify physical/on-screen keyboard mode.

[Report bugs and request features](https://github.com/gerrymoth/TaskMOTH/issues).

GitHub issues are public. Do not upload personal task data, private work information, passwords or unredacted sensitive screenshots.

## Source code and licensing

This is the **public information, release and feedback repository**. The Android Studio source is maintained in a **separate private repository** and is not publicly distributed at this stage. No open-source licence is granted by this README.

---
*TaskMOTH is part of the MOTH apps family.*
