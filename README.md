#  HR Automation Dashboard

An Excel-based HR operations dashboard built to give People teams a single, clean view of their entire workforce — headcount, attrition, productivity, risk, resource allocation, and payroll — without having to dig through five different spreadsheets.

This was built as a real-world HR automation project covering 100 employees across India and the US, spanning FY 2025.

---

## What's Inside

The workbook has 8 interconnected sheets, each serving a specific HR function:

| Sheet | What it does |
|---|---|
| **Dashboard** | Executive summary — headcount KPIs, department strength, quarterly attrition, productivity snapshot, intern LWD alerts, probation alerts, and active risk records |
| **Org Chart** | Full reporting hierarchy across all 11 managers and their direct reports |
| **India Employee Database** | Master data for 70 India-based employees — designation, department, skillset, joining date, status |
| **US Employee Database** | Master data for 30 US-based employees — same fields plus current allocation % and annual CTC in USD |
| **RM Data** | Monthly resource allocation tracker — which project each employee is on, and at what % capacity, for all 12 months of FY 2025 |
| **Finance** | Full CTC breakdown (annual and monthly) for every employee in both INR and USD |
| **Productivity** | Month-by-month average hours/day per employee, with a ⚠ flag for anyone consistently clocking below 8 hrs |
| **Risk Report** | HR-maintained risk register — 15 active records with risk category, level, mitigation action, and resolution status |
| **Offboarded Resources** | Complete exit log for FY 2025 — 19 exits with reason, quarter, notice period served, and rehire eligibility |

---

## Key Metrics at a Glance (FY 2025)

- **Total Headcount:** 100 (70 India | 30 US)
- **Confirmed Employees:** 86
- **Interns on Roll:** 7
- **Annual Attrition:** 19% (19 exits across 4 quarters)
- **Avg Productivity:** 8.32 hrs/day (both regions)
- **Employees Below 8 Hrs/Day:** 23 (23% of workforce)
- **Active Risk Records:** 15 (2 High, 6 Medium, 7 Low)
- **Departments Tracked:** 10 (Finance, Engineering, Product, Design, HR, Data Science, Legal, Marketing, Sales, Operations)

---

## Features

**Smart Alerts on the Dashboard**
- Intern Last Working Day (LWD) alert — flags interns whose tenure ends within the next 45 days
- Probation Confirmation alert — surfaces employees due for confirmation within 30 days
- Both are auto-calculated from the employee database so you don't have to manually track dates

**Risk Register**
- Tracks categories like Flight Risk, Skill Gap, Interpersonal Conflict, Performance Issue, Health & Well-being, and Compliance Concern
- Each record has a risk level (High/Medium/Low), a mitigation action (PIP, counseling, 1:1, training), and a current status (Open / In Progress / Resolved)

**Resource Management**
- Month-by-month project allocation for all 100 employees across FY 2025
- Projects tracked: Atlas, Zenith, Nexus, Nova, Falcon, Apollo, Titan, Helix, Orion, Vega, and internal BAU/Support/Training buckets

**Dual-Currency Financials**
- CTC in both INR and USD for every employee
- Monthly and annual breakdowns ready for payroll reporting

---

## File Structure

```
HR_Automation_DASHBOARD.xlsx
├── Dashboard           ← Start here
├── Org Chart
├── India Employee Database
├── US Employee Database
├── RM Data
├── Finance
├── Productivity
├── Risk Report
└── Offboarded Resources
```

---

## How to Use

1. Open `HR_Automation_DASHBOARD.xlsx` in Microsoft Excel (2016 or later recommended)
2. Head to the **Dashboard** sheet first — it gives you the full picture at a glance
3. Dive into individual sheets for detailed data
4. To update alerts (intern LWD, probation), just update the **India/US Employee Database** sheets with current dates — the Dashboard will reflect changes automatically
5. For new joiners, add a row to the relevant employee database and fill in all columns

> **Note:** The Dashboard uses Excel formulas referencing other sheets. Avoid renaming sheets or deleting columns — it will break the references.

---

## Tech Stack

- **Microsoft Excel** — core platform
- **Excel Formulas** — COUNTIFS, IF, date arithmetic for alerts and KPI calculations
- **Conditional Formatting** — used for productivity flags and risk level highlights
- **No macros or VBA** — fully formula-driven, works on any Excel installation without enabling macros

---

## What This Project Demonstrates

- Designing a multi-sheet relational HR data model in Excel
- Building an executive dashboard that auto-updates from raw data sheets
- Implementing rule-based alerting (date-based triggers for intern exits and probation deadlines)
- Tracking workforce risk with a structured HR register
- Handling dual-currency payroll data (INR + USD) across geographies
- Resource utilization tracking across projects and time periods

---

## Potential Enhancements

- Connect to Power BI for visual dashboards and trend charts
- Automate the Excel refresh using Python (openpyxl) or Power Query
- Add a headcount forecasting sheet for hiring pipeline
- Build an email alert system using Python + smtplib to notify HR when LWD or probation dates are approaching
- Migrate to a proper HRMS or database (PostgreSQL + a simple Flask/Streamlit frontend) for multi-user access

---

## Author

**Vinitha Abhinashree M**  
BSc Data Science & Applications — IIT Madras  
AI Programming Assistant Trainee — NSTI Bengaluru (Microsoft × DGT × Edunet Foundation)

[LinkedIn](https://www.linkedin.com/in/vinitha88/) · [GitHub](https://github.com/VinithaAbhinashree9)

---

## License

This project is for educational and portfolio purposes.
