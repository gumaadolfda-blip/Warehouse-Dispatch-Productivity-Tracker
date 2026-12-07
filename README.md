# Warehouse & Dispatch Productivity Tracker: 5-Tab Excel Operational & Shift BI Engine

**Author:** Guma Adolf | Founder & Lead Data Architect, NG Advisory Co.  
**Live Interactive App:** [ng-advisory-co.streamlit.app](https://ng-advisory-co.streamlit.app)  
**LinkedIn:** [linkedin.com/in/gumadolf](https://www.linkedin.com/in/gumadolf)  
**Operational Alignment:** UAE Warehouse, Port-Adjacent Logistics & Multi-Shift Execution

---

## Executive Overview

The **Warehouse & Dispatch Productivity Tracker** (`Warehouse_Dispatch_Productivity_Tracker_Template.xlsx`) is a plug-and-play **5-tab Excel operations workbook** built for warehouse supervisors, dispatch leads, and multi-shift logistics teams. It centralizes shift batch logging, floor throughput (`Units Per Hour`), error/rework tracking, zone/team rollups, and labor cost estimation in **AED** across up to **500 operational entries** (`Rows 6–505`)[cite: 12, 13, 14].

Rather than leaving daily floor performance trapped in disconnected spreadsheets, the workbook connects raw shift inputs to automated formulas, status badges, and a visual executive dashboard[cite: 12, 13, 14].

---

## Sample Benchmark Snapshot (16 Logged Batches)

| Metric | Sample Value | Operational Context |
| :--- | :--- | :--- |
| **Total Actual Units** | **7,930** | Across 16 logged shift/wave batches[cite: 12, 13, 14] |
| **Overall Productivity (UPH)** | **50.0** | 7,930 actual units across 158.5 actual hours[cite: 12, 14] |
| **Total Labor Cost** | **4,438 AED** | Calculated dynamically from actual hours and configured rate[cite: 12, 14] |
| **Shift Error Rate** | **0.8% – 1.6%** | Morning: `0.8%` • Night: `0.9%` • Evening: `1.6%`[cite: 14] |

### Activity Breakdown (Sample Log)

| Activity Type | Batches | Actual Units | Actual Hrs | Actual UPH | Labor Cost (AED) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Receiving** | 2 | 900 | 19.7 | 45.7 | 552 |
| **Put-Away** | 1 | 510 | 9.8 | 52.0 | 274 |
| **Order Picking** | 4 | 2,150 | 40.8 | 52.7 | 1,142 |
| **Packing** | 4 | 2,350 | 39.8 | 59.0 | 1,114 |
| **Dispatch Loading** | 4 | 1,695 | 40.6 | 41.7 | 1,137 |
| **Cycle Count** | 1 | 325 | 7.8 | 41.7 | 218 |
| **Total / Overall** | **16** | **7,930** | **158.5** | **50.0** | **4,438**[cite: 14] |

### Shift Breakdown (Sample Log)

| Shift | Batches | Actual Units | Error Rate | Labor Cost (AED) |
| :--- | :---: | :---: | :---: | :---: |
| **Morning Shift** | 7 | 3,560 | 0.8% | 1,968 |
| **Evening Shift** | 7 | 3,735 | 1.6% | 1,985 |
| **Night Shift** | 2 | 635 | 0.9% | 484[cite: 14] |

---

## Workbook Architecture (5 Integrated Tabs)

* **`Dashboard`**
  * Displays top KPI cards (`TOTAL ACTUAL UNITS`, `OVERALL PRODUCTIVITY (UPH)`, `ON-TARGET RATE (%)`, `TOTAL LABOR COST (AED)`), activity and shift tables, and an embedded column chart (`Actual Units by Activity Type`)[cite: 12, 14].
* **`Start_Here`**
  * Provides quick-start instructions, tab ownership, color-coding conventions, and safe formula-editing rules[cite: 14].
* **`Task_&_Shift_Log`**
  * Pre-wired across `Rows 6–505` for `Date`, `Shift`, `Zone / Dock`, `Activity Type`, `Team Lead`, `Planned Units`, `Actual Units`, `Planned Hrs`, `Actual Hrs`, `Error Units`, `Delay / Variance Reason`, and `Batch / Wave ID`, with automated formulas for `Actual UPH`, `Labor Cost (AED)`, and `SLA Status`[cite: 12, 14].
* **`Zones_&_Teams`**
  * Maps zone/dock IDs (`ZN-01` to `ZN-06`), shifts, and team leads (`Tariq Al-Mansoor`, `Nadia Hassan`, `Rami Khoury`, `Faisal Al-Suwaidi`) with automatic rollups for batches, actual units, and labor cost[cite: 13].
* **`Settings_&_Targets`**
  * Houses configurable operational targets, error tolerances, labor cost parameters, activity target UPH benchmarks, and dropdown lists[cite: 12, 13, 14].

---

## Dashboard & Rollup Previews

* `DASHBOARD10.png` — Executive KPI cards, activity performance breakdown, and `Actual Units by Activity Type` chart[cite: 12]
* `DASHBOARD11.png` — Full activity totals row and shift performance table (`Morning Shift`, `Evening Shift`, `Night Shift`)[cite: 14]
* `ZONES.png` — `Zones_&_Teams` reference table and summary rollups across shifts and team leads[cite: 13]

---

## Safe Editing & Usage Rules

* **Edit Light-Blue Input Cells:** Enter dates, shifts, zones, activities, units, hours, error counts, and target settings in the shaded input cells[cite: 12, 13, 14].
* **Preserve Formula Columns:** Keep calculated columns (`Actual UPH`, `Labor Cost (AED)`, `SLA Status`, and rollup totals) formula-driven rather than overwriting them with static values[cite: 12, 13, 14].
* **Customize for Your Operation:** Adapt shifts, zones/docks, team leads, activity UPH targets, and labor rates in `Settings_&_Targets` and `Zones_&_Teams`[cite: 12, 13, 14].

---

## Contact & NG Advisory Co.

* **Founder & Lead Data Architect:** Guma Adolf[cite: 15]
* **Email:** `guma.adolf.da@gmail.com`
* **Phone / WhatsApp:** `+971 56 123 3978`
* **Live Portfolio App:** [ng-advisory-co.streamlit.app](https://ng-advisory-co.streamlit.app)[cite: 15]
* **LinkedIn:** [linkedin.com/in/gumadolf](https://www.linkedin.com/in/gumadolf)[cite: 15]
