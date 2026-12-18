# RAID Register (Excel)

**Current version:** 2.3 (2026-12-17). Each file shows its version, release date and what changed on the ReadMe tab (VERSION section).

Free Excel register for a program or project's **Risks, Assumptions, Issues and Dependencies**, plus **Actions and Decisions**, from **[Stronghold Consulting Group](https://strongholdconsulting.group/)**.

Every item is scored, risks are plotted on a 5×5 heat map, the top items are ranked on summaries and a dashboard, and period-by-period history shows trends.

No macros, works for any industry, and licensed under CC BY 4.0: free to use and adapt, with credit.

---

## What's in this repository

| File | What it is |
|---|---|
| [`RAID_Register_BLANK.xlsx`](https://github.com/StrongholdConsultingGroup/raidregister/raw/main/RAID_Register_BLANK.xlsx) | Empty register: start here |
| [`RAID_Register_EXAMPLE.xlsx`](https://github.com/StrongholdConsultingGroup/raidregister/raw/main/RAID_Register_EXAMPLE.xlsx) | The same file filled with a fictional ERP program, to explore |

Click a file name to download it. These links always give the newest version.

---

## Features

- **Risk Issue Entry**: one log for risks, issues, assumptions and dependencies.
  - **Scoring**: probability % and severity 1–5 give a probability band, a risk score and a Red/Amber/Green rating.
  - **Item details**: status, response strategy, cost and schedule impact, and owner.
- **Action Decision Entry**: actions and governance decisions, with owners, due dates, days remaining and links to the related risk or issue.
- **Issue Risk Heat Map**: a 5×5 probability × severity matrix showing item titles or counts.
  - You choose the scope (risks, issues or both), the maximum number of items per cell, and up to three sort rules for crowded cells.
- **RAID Dashboard**: open items by rating, trend arrows against last period, and the top program risks, issues, actions and decisions.
- **Registers and summaries**: sorted registers and Red/Amber summaries for risks, issues, and actions and decisions.
- **History**: one snapshot per week, month or quarter for trend reporting.
- **Works with the *Program & Project Status Report* tool**: filter to one project and paste its rows onto that tool's RAID tab. Items marked "Show on status report?" = N stay off the report.
- **Built-in guidance**:
  - a ReadMe and a detailed How To (setup, daily use, PMI definitions, settings);
  - colour-coded columns (required, optional, if needed, automatic) and notes on every column heading;
  - a colour scheme you choose in Tool Settings;
  - protected report tabs.

## Requirements

Microsoft 365, or Excel 2021 or later (Windows, Mac or web).

## Quick start

1. Download `RAID_Register_BLANK.xlsx` and save it in your program's shared folder.
2. Open it and read the **How To** tab: set your program name, and your projects, PMs and owners on User Defined Fields.
3. Log items on Risk Issue Entry and Action Decision Entry, and review the RAID Dashboard and Heat Map.
4. At each period end, paste the history snapshot (How To › Log Period History).

---

## Licence

© 2026 Stronghold Consulting Group. Created by Marshall Stawart.

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt these files, including commercially, if you credit Stronghold Consulting Group, link to the licence, and say if you made changes. The files are provided as is, without warranty.

## Version history

| Version | Date | Notes |
|---|---|---|
| 2.2 | December 2026 | Risk Issue Entry reorganized: Title, Show on Heat Map? and Show on status report? now sit together at the left; dates moved after Short Description; ID to Title frozen while you scroll across. New colours. |
| 2.0 | December 2026 | First public release: Assumption and Dependency types, "Show on status report?" column, colour-coded columns, heading notes, colour scheme, ReadMe |
| 2.1 | December 2026 | More colour choices in the colour scheme; removed the Theme Accent option (Excel blocks theme colour changes while tabs are protected). |

| 2.3 | 2026-12-17 | New colours and VERSION section on the ReadMe. |