# Employee Performance Review & Annual Work Planning Excel Template (KPI Tracker & Appraisal Dashboard)

<img width="1648" height="1228" alt="Employee Performance Review and Annual Work Planning Excel Dashboard preview" src="https://github.com/user-attachments/assets/e0661783-d671-4d78-a4fc-701ec18bc216" />

![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Format: Excel Workbook (.xlsx) + Browser Trial](https://img.shields.io/badge/Format-Excel%20Workbook%20%28.xlsx%29%20%2B%20Browser%20Trial-blue)
![Use Case: Annual Work Planning, KPI Tracking & Weighted Appraisals](https://img.shields.io/badge/Use%20Case-KPI%20Tracking%20%26%20Weighted%20Appraisals-orange)

An **Employee Performance Review and Annual Work Planning Excel Template (`.xlsx`)** built for team leads, HR generalists, department heads, operations managers, and small business owners. It connects **annual work planning**, **ongoing task execution tracking**, **automated RAG (Red-Amber-Green) deadline risk alerts**, **two-layer weighted KPI scoring**, and **structured HR reporting** inside a single local workbook—with a pre-flattened export table ready for Power BI or other BI tools.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/Employee-Performance-Review/) — Explore a representative task-tracking, RAG alert, and weighted scoring workflow in your browser to see how the evaluation logic operates. This browser trial demonstrates the problem-solving process; it does not include the full 10-worksheet Excel architecture, local multi-cycle record keeping, printable executive reports, or Power BI export layer.

**Use the Excel workbench:** [Get the Employee Performance Review & Annual Work Planning Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/oqwcut?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=employee-performance-dashboard) — Run the full offline evaluation model on your own staff roster and annual work plans, keep sensitive personnel records on your local drive, and reuse the workbook across quarterly and annual review cycles.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience designed to help you test the core scoring and schedule-alert logic in a browser before adopting the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete, local operational tool built across ten structured worksheets—separating configuration, master data entry, dynamic calculations, management dashboards, printable scorecards, and BI integration.

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring the weighted scoring and RAG alert workflow with sample inputs | Running ongoing annual work planning, QBR tracking, and formal staff appraisals locally |
| **Access & Format** | Free browser walkthrough (no installation or account required) | Local Microsoft Excel `.xlsx` workbook (available via [Theseus Workshop](https://www.theseusworkshop.com/l/oqwcut?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=employee-performance-dashboard)) |
| **Privacy & Local Data Control** | Runs in a web browser; use synthetic test records only | Runs offline on your local drive; employee rosters and appraisal scores stay in your own files |
| **Save & Reuse Across Review Cycles** | Session-based trial only; not built for permanent HR archiving | Save local historical archives and reuse across unlimited quarterly and annual cycles |
| **Configurable Scoring Rubric & RAG Rules** | Representative preset view | Dedicated `Lookup_Settings` sheet for dimension weights, scoring scales, and RAG day thresholds |
| **Relational Roster & Task Management** | Limited sample entry | Structured `Employee_Master`, `Task_Master`, and `Evaluation` input tables with ID validation |
| **Automated RAG Overdue Risk Alerts** | Representative status demonstration | Live `TODAY()` schedule-variance engine calculating delay days and Amber/Red flags in `Calculation_Engine` |
| **Two-Layer Weighted KPI Scoring** | Simplified calculation preview | Full weighting across both evaluation dimensions (e.g., Quality, Timeliness) and individual task importance |
| **Dashboards & Printable Scorecards** | Basic summary view | Dedicated `Employee_Summary`, `Executive_Dashboard`, and print-ready `Executive_Report` worksheets |
| **BI Integration Export** | — | Dedicated `PowerBI_Data` flattened fact table ready for Power BI or Tableau |

*Note: Current pricing, delivery details, and commercial terms for the Excel workbook are listed on the [official product page](https://www.theseusworkshop.com/l/oqwcut?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=employee-performance-dashboard).*

---

## What It Helps You Track

Static year-end appraisal forms record subjective ratings after deadlines have already passed, while disconnected project sheets leave managers reconciling conflicting numbers before every review cycle. This workbook maps recurring performance-management bottlenecks to one connected Excel data model:

| User Question / Management Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **How do I connect annual goals to actual year-round execution?** | Links annual objectives, planned due dates, actual finish dates, and `% Complete` inside `Task_Master` directly to final evaluations. | Grounds quarterly and annual performance reviews in 12 months of tracked delivery records rather than year-end memory. |
| **How do I spot delayed deliverables before they derail team targets?** | Compares planned vs. actual completion dates against `TODAY()` and configurable **RAG (Red-Amber-Green)** warning thresholds in `Lookup_Settings`. | Flags approaching deadlines (Amber) and overdue tasks (Red) early so managers can reallocate workload before deadlines fail. |
| **How do I grade employees fairly across tasks of different importance?** | Applies a two-layer **weighted evaluation matrix** combining rubric dimension weights (Quality, Timeliness, Accuracy, Completion, Documentation) with per-task strategic weights. | Produces objective, mathematically weighted scores reflecting true business impact instead of unweighted task counts. |
| **How do I compare department execution without merging separate sheets?** | Aggregates individual task tables and employee scores centrally through `Calculation_Engine` into `Employee_Summary` and `Executive_Dashboard`. | Gives department heads and HR an organization-wide view of completion rates, active workload, and team performance averages. |
| **How do I prepare individual scorecards and BI datasets quickly?** | Feeds print-formatted summaries (`Executive_Report`) and a pre-flattened fact table (`PowerBI_Data`) directly from the core tables. | Supports structured 1-on-1 appraisal meetings and downstream Power BI / Tableau reporting without manual reformatting. |

---

## Quick Start Workflow

The Excel workbook separates configuration, data entry, calculation logic, and reporting so you can set up a review cycle and maintain it cleanly in four steps:

### Step 1: Configure Evaluation Rules & RAG Thresholds (`Lookup_Settings`)
Set your organization's scoring scale, evaluation dimension weights (confirming they total $100\%$), RAG warning day thresholds (e.g., 7 days before due date), and review period parameters. All downstream formulas read directly from this central configuration sheet.

### Step 2: Enter Staff Roster, Annual Work Plan & Scores (`Employee_Master`, `Task_Master`, `Evaluation`)
Enter or paste your employee directory (with unique Employee IDs and Manager IDs) into `Employee_Master`, log annual objectives with planned due dates and task weights in `Task_Master`, and record dimension scores in `Evaluation`. Lookup formulas automatically enrich task rows with department and manager attributes.

### Step 3: Review Live Risk Alerts, Weighted Scores & Dashboards (`Employee_Summary`, `Executive_Dashboard`, `Executive_Report`)
Open the reporting sheets to review individual weighted grades, task lifecycle statuses, overdue day counts, department comparisons, and print-ready employee appraisal summaries calculated automatically by `Calculation_Engine`.

### Step 4: Run Recurring Check-Ins & Export for BI (`PowerBI_Data`)
Update task progress and actual completion dates ahead of monthly check-ins or Quarterly Business Reviews (QBRs) to spot schedule drift early. When broader reporting is needed, connect your BI tool directly to the flattened `PowerBI_Data` worksheet.

> **Browser Demo vs. Full Excel Scope:** You can test a simplified version of Steps 1–3 with sample inputs in the [Interactive Browser Trial Experience](https://hyvoid.github.io/Employee-Performance-Review/). Full relational roster/task management, local multi-cycle archiving, printable `Executive_Report` scorecards, and `PowerBI_Data` exports require the [Excel Workbook (`.xlsx`)](https://www.theseusworkshop.com/l/oqwcut?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=employee-performance-dashboard).

---

## The Business Logic & Methodology

### The Industry Logic Behind Continuous Performance Management (and 4 Costly Blind Spots)

> **Core Principle:** Reliable performance reviews cannot be reconstructed from memory at year-end. Objective evaluation requires linking *what was planned*, *how reliably it was delivered*, and *how much each deliverable mattered* in one continuous record.

Standard appraisal spreadsheets frequently break down because of four recurring management blind spots:

#### 1. The "December Memory Trap" (Recency Bias vs. Continuous Records)
- **What happens in practice:** Managers write annual goals in Q1, file the document away, and then grade employee performance in December based on whatever happened over the last few weeks.
- **Why the common approach fails:** Unstructured year-end reviews are heavily skewed by recency bias—recent wins or recent mistakes overshadow earlier high-impact work.
- **The consequence:** Strong contributors from earlier quarters feel overlooked, while recurring mid-year execution issues go unaddressed until the review year is already over.
- **How this workbook addresses it:** The workbook follows a continuous **Plan -> Execute -> Monitor -> Evaluate** data flow, keeping every task's dates, progress, and evaluation scores connected from Q1 through Q4.

#### 2. High Quality Scores Masking Chronic Schedule Drift
- **What happens in practice:** An employee delivers a polished final document several weeks after the planned deadline and still receives a high overall rating because the evaluation form focuses primarily on output quality.
- **Why the common approach fails:** Grading deliverable quality in isolation ignores schedule discipline and downstream delays caused to other teams.
- **The consequence:** Management sees high average scores on paper while project timelines repeatedly slip in practice.
- **How this workbook addresses it:** `Calculation_Engine` evaluates execution reliability separately using `TODAY()`, planned vs. actual completion dates, calculated delay days, and configurable RAG flags, while factoring Timeliness directly into the weighted score.

#### 3. Treating Minor Administrative Tasks Equal to Strategic Objectives
- **What happens in practice:** A simple average across all completed tasks scores an employee who finishes ten routine checklist items at $100\%$ higher than a specialist delivering a complex, business-critical project at $85\%$.
- **Why the common approach fails:** Unweighted averages measure task volume rather than business contribution.
- **The consequence:** Staff are inadvertently incentivized to prioritize easy, low-impact tasks over harder strategic goals.
- **How this workbook addresses it:** The model applies a **two-layer weighting structure**—dimension weights configured in `Lookup_Settings` plus individual task weights (validated to total $100\%$ per employee) in `Task_Master`.

#### 4. Disconnected "Spreadsheet Silos"
- **What happens in practice:** Team leads track daily tasks in one spreadsheet, department managers maintain QBR summaries in a second file, and HR collects individual Word or Excel appraisal forms separately.
- **Why the common approach fails:** Copying numbers manually across independent files causes version drift, broken links, and conflicting department totals.
- **The consequence:** Managers spend review seasons reconciling mismatched spreadsheets instead of coaching employees, and leadership loses trust in summary reports.
- **How this workbook addresses it:** Every chart, printable summary, and BI export pulls from a **Single Source of Truth (SSOT)**: employee records exist once in `Employee_Master`, tasks once in `Task_Master`, and evaluations once in `Evaluation`.

---

### Why Understanding Weighted Performance Tracking Is Easy — But Applying It Yourself Breaks Down

In concept, combining task tracking with weighted KPI scoring sounds straightforward. In practice, homemade Excel trackers quickly become fragile because multiple relational and time-sensitive variables must stay synchronized across employees and review cycles:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Employee-to-Task Relational Links** | Copying employee names, departments, and managers onto every task row causes typos and breaks `SUMIFS` / `AVERAGEIFS` rollups when someone transfers teams. | Stores staff once in `Employee_Master` and uses `XLOOKUP()`, `MAP()`, and `LAMBDA()` to enrich `Task_Master` dynamically by unique Employee ID. |
| **Two-Layer Weight Validation** | Manual formulas rarely check whether rubric dimension weights or each employee's individual task weights actually sum to $100\%$, silently distorting scores. | Centralizes dimension weights in `Lookup_Settings` (`SUM` check to $100\%$) and validates per-employee task weights across the data model. |
| **Live Schedule Variance & RAG States** | Hard-coded "On Track / Late" text dropdowns go stale within days unless managers manually check every due date against the calendar. | Uses `LET()`, `MAP()`, and `TODAY()` in `Calculation_Engine` to compute live lifecycle status, overdue days, and Amber/Red RAG alerts automatically. |
| **Dynamic Row Expansion** | Adding new hires or mid-year objectives requires dragging formulas down, extending chart ranges, and refreshing pivot tables—introducing `#REF!` or missed rows. | Uses modern Excel dynamic arrays (`FILTER()`, `UNIQUE()`, `HSTACK()`, `VSTACK()`) so summaries and reports expand automatically from the source tables. |
| **Duplicate Reporting & BI Prep** | Building executive slides and Power BI tables separately from raw appraisal sheets creates conflicting numbers across reports. | Generates `Employee_Summary`, `Executive_Dashboard`, `Executive_Report`, and flattened `PowerBI_Data` from one shared `Calculation_Engine`. |
| **Invalid Data & Spill Conflicts** | Duplicate IDs, missing due dates, or out-of-range progress percentages can corrupt downstream lookups silently. | Applies explicit validation rules for unique IDs, valid Manager IDs, progress bounds ($0\%$–$100\%$), numeric score bounds ($0$–$100$), and required due dates. |

---

### Everyday DIY Spreadsheets & Heavy HR SaaS vs. This Workbook

Small and mid-sized teams typically choose between maintaining ad-hoc spreadsheets or adopting subscription HRIS software. Each approach has clear trade-offs:

| Real-World Challenge | Common DIY Sheets / Heavy HR SaaS Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Setup & Ownership** | DIY sheets require building lookup logic and dashboards from scratch; enterprise HR SaaS platforms involve recurring per-seat subscriptions and multi-week onboarding. | Provides a pre-structured, local `.xlsx` workbook you can deploy immediately and reuse across cycles without recurring SaaS seats. |
| **Linking Daily Work to Appraisals** | DIY appraisal forms are usually filled out once a year in Word/Excel; many SaaS suites separate task execution from HR appraisal modules. | Keeps annual work plans (`Task_Master`), progress/delay monitoring, and formal scoring (`Evaluation`) linked inside one workbook. |
| **Customizing Scoring Criteria** | DIY sheets hard-code weights into cell formulas; rigid SaaS templates can restrict custom task-level weighting. | Lets managers adjust dimension weights, RAG day thresholds, and per-task weights centrally in `Lookup_Settings` and `Task_Master`. |
| **Data Privacy & Local Control** | Cloud HR platforms store sensitive personnel records on third-party servers; ad-hoc local sheets often scatter across unversioned email attachments. | Keeps structured personnel, task, and evaluation records offline on your own local drive—while leaving file access control and HR governance under your organization's responsibility. |
| **Executive & BI Reporting** | Manual copy-pasting into slides is slow and error-prone; SaaS BI connectors often require higher-tier plans. | Outputs `Executive_Dashboard`, print-ready `Executive_Report` scorecards, and a structured `PowerBI_Data` table directly from the operational tables. |

---

## Who Uses It & Supported Scenarios

### Intended Users
- **First-Time Managers & Team Leads:** Establish a transparent, weighted grading rubric for 1-on-1 reviews and track team deliverables throughout the year.
- **HR Generalists, HR Managers & People Ops Teams:** Standardize quarterly and annual performance reviews across departments while keeping appraisal records local.
- **Small Business Owners & Startup Founders:** Run structured KPI tracking and accountability reviews in Excel without committing to recurring per-seat HR SaaS subscriptions.
- **Operations Managers, PMO & Delivery Leads:** Monitor cross-team task completion rates, overdue RAG alerts, and workload distribution alongside formal staff evaluations.
- **Business Analysts & HR Reporting Specialists:** Maintain a clean, single-source spreadsheet model that outputs ready-to-connect `PowerBI_Data` tables without manual scrubbing.

### Supported Scenarios
- **Annual & Quarterly Performance Reviews (QBRs):** Consolidate objective delivery records and multi-dimensional scores for structured appraisal discussions.
- **Mid-Cycle Execution & Schedule Risk Intervention:** Spot high-weight tasks approaching their planned due dates (Amber RAG) before they turn into missed quarterly targets.
- **Departmental KPI Benchmarking:** Compare average completion rates, on-time performance, and weighted scores across teams inside `Executive_Dashboard`.
- **Printable Individual Scorecards & BI Pipelines:** Generate formatted individual summaries (`Executive_Report`) and flat-file datasets (`PowerBI_Data`) from the same records.

### Scope Boundaries & Limitations
This workbook is designed for **structured annual work planning, task-linked KPI tracking, RAG schedule monitoring, and weighted performance appraisals** in Microsoft Excel. Out of the box, it is **not** intended as:
- A multi-user web portal with employee self-service logins, role-based access permissions, or automated email reminders.
- A payroll, compensation banding, attendance/leave tracking, or applicant tracking (ATS) system.
- A jurisdiction-specific legal HR compliance or formal disciplinary record-keeping system (organizations should review local employment and privacy policies when storing staff evaluations).

---

## Technical Details

<details>
<summary><strong>For technical reviewers, Excel practitioners, and HR analysts</strong></summary>

### Workbook Architecture

The workbook uses a five-layer architecture across ten worksheets that separates configuration, operational data entry, calculation logic, management reporting, and BI integration:

```text
Lookup_Settings (Configuration)
        |
        v
Employee_Master (Staff Records)
        |
        v
Task_Master (Annual Work Plans & Dates)
        |
        v
Evaluation (Dimension Scores)
        |
        v
Calculation_Engine (Status, Delays, RAG, Weighted Scores)
        |
        +-----------------------+-----------------------+
        v                       v                       v
Employee_Summary       Executive_Dashboard       Executive_Report
        |
        v
PowerBI_Data (Flattened Fact Table)
```

| Layer | Worksheets | Primary Responsibility |
| :--- | :--- | :--- |
| **Configuration** | `Home`, `Lookup_Settings` | Navigation, global parameters, scoring dimension weights, RAG day thresholds, lookup dictionaries |
| **Data Input** | `Employee_Master`, `Task_Master`, `Evaluation` | Single-source staff directory, annual work plan tasks/weights/dates, evaluation dimension scores |
| **Calculation** | `Calculation_Engine` | Lifecycle status logic, `TODAY()` delay detection, RAG classification, two-layer weighted scoring, aggregations |
| **Reporting** | `Employee_Summary`, `Executive_Dashboard`, `Executive_Report` | Individual performance breakdowns, organization-wide dashboards, printable scorecards |
| **Integration** | `PowerBI_Data` | Flattened operational fact table structured for Power BI or Tableau ingestion |

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/Employee-Performance-Review/`) is a client-side browser demonstration showing a representative flow of task entry, RAG status flags, and weighted scoring. It does not replicate the ten-worksheet relational Excel architecture, `Lookup_Settings` governance, `Executive_Report` print layouts, `PowerBI_Data` fact table, or local `.xlsx` multi-cycle file storage.

### Illustrative Example Scenario: Q2 Performance Intervention

*The following scenario is an illustrative example demonstrating how the calculation engine surfaces schedule risks mid-year:*

A company with **120 employees** configures its Operations Department evaluation weights in `Lookup_Settings`:
- **Quality:** $30\%$ | **Timeliness:** $20\%$ | **Accuracy:** $20\%$ | **Completion:** $20\%$ | **Documentation:** $10\%$
- **Amber (Yellow) RAG Warning Threshold:** 7 days before planned due date

During Q2, one employee manages four weighted objectives in `Task_Master`:

| Task | Task Weight | Progress | Planned Due Date | Actual Finish |
| :--- | :---: | :---: | :---: | :---: |
| Customer Implementation | 35% | 100% | May 15 | May 13 |
| Internal Process Redesign | 30% | 82% | June 30 | — |
| Training Program | 20% | 100% | April 20 | April 28 |
| Documentation Improvement | 15% | 95% | July 5 | — |

Based on these entries, `Calculation_Engine` computes task lifecycle status, delay days (e.g., 8 days late on *Training Program*), dynamic RAG flags, weighted performance aggregation, department rollups, and `PowerBI_Data` updates. Even though overall progress appears strong, the dashboard flags that a high-weight objective (*Internal Process Redesign*, $30\%$ weight) has entered the Amber warning window—allowing the manager to reallocate support in Q2 rather than discovering a missed deliverable during December reviews.

### Formula Reference

- **`Lookup_Settings`:** Centralizes business rules and validates that evaluation dimension weights sum to $100\%$ (e.g., `=SUM(C2:C6)`).
- **`Employee_Master` & `Task_Master`:** Enriches task rows using `XLOOKUP()`, `MAP()`, and `LAMBDA()` to pull department and manager relationships dynamically from unique Employee IDs.
- **`Evaluation`:** Computes weighted dimension scores dynamically against `Lookup_Settings` arrays.
- **`Calculation_Engine`:** Uses `LET()`, `MAP()`, `TODAY()`, `FILTER()`, and `XLOOKUP()` to derive task lifecycle status, schedule variance / overdue days, RAG status, and weighted rollups.
- **Reporting & `PowerBI_Data`:** Uses `FILTER()`, `UNIQUE()`, `HSTACK()`, `VSTACK()`, and `AVERAGEIFS()` to build dynamic summaries and flattened BI datasets.

### Input Validation Rules

| Field | Validation Rule | Error / System Behavior |
| :--- | :--- | :--- |
| **Employee ID / Task ID** | Must be unique | Duplicate IDs invalidate downstream lookups and reporting |
| **Manager ID** | Must exist in `Employee_Master` | Triggers an `Unknown manager` warning |
| **Task Weight** | Should total $100\%$ per employee | Triggers a global validation warning |
| **Progress** | Allowed range: $0\%$–$100\%$ | Out-of-range values block lifecycle status calculations |
| **Performance Scores** | Numeric ($0$–$100$) | Non-numeric entries return `#VALUE!` |
| **Planned Due Date** | Required for all tasks | Delay day and RAG calculations cannot execute without a due date |

### Software Compatibility Note

Because this workbook relies on modern Excel dynamic array, lambda, and array-shaping functions (`XLOOKUP()`, `LET()`, `MAP()`, `LAMBDA()`, `FILTER()`, `UNIQUE()`, `HSTACK()`, `VSTACK()`), **Microsoft 365** or **Excel 2024** (or Excel for the Web) is required for full automated functionality. Earlier perpetual Excel versions that do not support `LAMBDA` / `HSTACK` / `VSTACK` are not compatible.

</details>

---

## Questions, Feedback & Ongoing Product Updates

This product is maintained and improved through practical use and user feedback. If you use the tool, you can ask questions, suggest improvements, report issues, or follow product updates through the links below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest an improvement](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the Report a bug issue form](https://github.com/HyVoid/Employee-Performance-Review/issues/new?template=bug-report.yml) under this repository's **Issues** tab (include your workbook version, Excel version, affected worksheet or workflow area, expected vs. actual result, and reproducible steps).
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, employee names, personnel IDs, appraisal narratives, manager comments, compensation figures, disciplinary records, health or absence data, or identifiable performance scores in public GitHub issues or discussions. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—check the current implementation before testing and use fictional employee IDs and synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical industry frameworks, simplified into everyday Excel tools.**

Theseus Workshop turns established business and operational logic into practical, lightweight decision tools. Our focus is to make useful analysis accessible through familiar spreadsheets, with clear workflows and without unnecessary software complexity.

- **Get this tool:** [Employee Performance Review & Annual Work Planning Excel Workbook](https://www.theseusworkshop.com/l/oqwcut?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=employee-performance-dashboard)
- **Browse all toolkits:** [Theseus Workshop](https://www.theseusworkshop.com)

### Companion Tools

If you are managing team capacity, project execution, and workforce planning alongside employee performance reviews, these adjacent tools cover related workflows:

- **[workforce-planning-payroll-excel-dashboard](https://github.com/HyVoid/workforce-planning-payroll-excel-dashboard)** — Consolidates payroll spending, annual contracted hours, overtime ratios, and workforce utilization into one cross-department capacity planning framework.
- **[project-timesheet-cost-calculator-excel](https://github.com/HyVoid/project-timesheet-cost-calculator-excel)** — Tracks project labor hours, cost allocation, and profitability across active project portfolios to spot time and margin drift.
- **[crew-scheduling-excel-template](https://github.com/HyVoid/crew-scheduling-excel-template)** — Forecasts team and crew demand across shifting project timelines to identify staffing gaps over a 12-month horizon.
- **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — Connects production plans and labor data to evaluate capacity utilization, labor cost allocation, and staffing decisions.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

You are free to use, modify, and distribute repository materials covered by this license in accordance with the terms of the Apache License 2.0. Any redistributed versions should retain the original license and attribution notices. See the `LICENSE` file for the complete license text. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Stay Connected with Theseus Workshop

This workbook is part of a wider collection of practical tools for recurring business decisions. **Theseus Workshop** turns established business and industry logic into straightforward Excel tools that everyday operators can use—without unnecessary software complexity.

If you would like to hear about new tools, practical workflow ideas, and updates from our work, you are welcome to follow along *(completely optional)*:

1. **Browse all toolkits:** [Theseus Workshop](https://theseusworkshop.com)
2. **Read the Journal:** [learn the magic here](https://blog.theseusworkshop.com/)
3. **subscribe to our latest updates:** [let's see what's cool next](https://theseusworkshop.com/subscribe)

Thank you again for being part of **Theseus Workshop**. We hope this workbook makes your work planning and performance reviews clearer, smoother, and more rewarding.
