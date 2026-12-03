# Manufacturing Downtime Analysis

### DEPI Final Project — Team 2

![Manufacturing Downtime Analysis — DEPI Final Project Team 2](https://raw.githubusercontent.com/maihendawy/Manufacturing-Downtime-Project-/main/assets/project-cover.png)

---

## 📊 Project Overview

Manufacturing downtime affects production continuity, repair costs and production output. This project analyses **4,200 recorded downtime events** from **2023 to 2024**, covering **4 plants, 12 production lines, 47 machines and 6 product types**.

Using **Power Query and Power BI**, the team cleaned the data, built the data model, created **37 DAX measures** and developed an interactive report with **5 pages**. The analysis identifies major downtime drivers and proposes priorities for operator training, product quality, equipment maintenance and material supply.

---

## Business Objectives

- Identify the main recorded downtime groups, categories and reasons.
- Compare downtime across plants, production lines, machines, shifts and product types.
- Measure event frequency, downtime hours, repair costs and recorded units lost.
- Identify operators, product types and machines to prioritise for review.
- Present the findings through an interactive Power BI report.

---

## 📈 KPIs

| KPI | Value |
| --- | ---: |
| Recorded downtime events | 4,200 |
| Recorded downtime hours | 4,330.42 hours |
| Recorded repair cost | €2,051,255.96 |
| Recorded units lost | 387,929 |
| Average event duration | 61.86 minutes |
| Unplanned events | 3,039 |
| Unplanned share of event counts | 72.36% |

These figures cover the complete 2023–2024 dataset with all report slicers set to **All**.

---

## Dataset Overview

The source Excel workbook contains **3 core business tables**. One row in the downtime table represents one recorded machine-stop event.

**Analysis period:** 1 January 2023 to 31 December 2024.

## Dataset | Description

| Table | Description |
| --- | --- |
| **Fact_Downtime** | Contains **4,200 downtime events**, including the date, machine, shift, operator, product type, category, reason, duration, repair cost, units lost and status. |
| **Dim_Machine** | Contains **47 machines**, with each machine's plant, production line and machine type. |
| **Dim_Date** | Contains **731 calendar dates**, with year, quarter, month, week and other date attributes. |

The machine and date tables are linked to the downtime table through **Machine ID** and **Date**. This allows the report to filter and compare events by machine, plant, production line and time period.

### 🗂️ Data Model

![Core data model showing the 47 machines, 4,200 downtime events and 731 calendar dates](https://raw.githubusercontent.com/maihendawy/Manufacturing-Downtime-Project-/main/assets/data-model.png)

---

## Project Workflow

The work plan is organised into three stages:

![Project workflow from three Excel sheets through Power Query, the data model and 37 DAX measures to five Power BI report pages](https://raw.githubusercontent.com/maihendawy/Manufacturing-Downtime-Project-/main/assets/project-workflow.png)

### Week 1 — Data Modeling, Cleaning & Preprocessing

- Import the three source sheets and assign appropriate data types.
- Remove repeated attributes from the downtime table.
- Correct five Scheduled Inspection events from Unplanned to Planned.
- Check event IDs and table relationships, then prepare the core data model.

**Tools:** Power Query and Power BI Desktop.

**Deliverables:** Cleaned data queries, documented cleaning steps and a connected data model.

---

### Week 2 — Exploratory Data Analysis & Business Questions

- Analyse downtime frequency, duration, repair cost and units lost.
- Compare results across plants, machines, shifts, products and time periods.
- Create 37 DAX measures for KPIs, unplanned-event shares and review benchmarks.
- Identify the main findings and proposed improvement priorities.

**Tools:** Power BI Desktop and DAX.

**Deliverables:** Business questions, analytical measures, findings and proposed actions.

---

### Week 3 — Power BI Dashboard & Final Presentation

- Build five report pages with consistent formatting and navigation.
- Add slicers and drill-down analysis for downtime groups, categories and reasons.
- Present operational, quality, equipment and material review priorities.
- Prepare the final report, presentation and GitHub documentation.

**Tools:** Power BI Desktop, Power Query, DAX and GitHub.

**Deliverables:** Interactive Power BI report, final project report and final presentation.

---

## Report Pages

| Page | Main focus |
| --- | --- |
| **Overview** | Dataset coverage, quarterly trends, product types and shifts. |
| **Impact Overview** | Repair costs, units lost, event duration and status. |
| **Downtime Problem** | Unplanned events, driver shares, repair costs and machine downtime hours. |
| **Operations & Quality** | Proposed operator training and product quality reviews. |
| **Equipment & Materials** | Technical maintenance and material supply priorities. |

---

## Technology Stack

- **Power Query:** Data importing, cleaning, transformation and validation.
- **Power BI Desktop:** Data modeling, report visuals, slicers, drill-down and navigation.
- **DAX:** KPI calculations, unplanned-event shares, benchmarks and priority selection.
- **Excel workbook:** Source data containing the three business tables.
- **GitHub:** Project documentation and file sharing.

---

## Expected Business Outcomes

### The project aims to provide evidence-based recommendations for:

- Prioritising the recorded downtime causes with the greatest frequency and impact.
- Reviewing training needs for operators with above-mean Operator Error event counts.
- Improving quality checks and process settings for selected product types.
- Focusing maintenance reviews on machines with above-mean technical event counts.
- Reviewing delivery delays, stockouts and supplier records to improve material availability.

**Proposed review priorities**

| Review area | Unplanned events | Affected entities | Mean events | Selected priorities |
| --- | ---: | --- | ---: | --- |
| Operator training | 393 | 116 operators | 3.39 | 51 operators |
| Product quality | 460 | 6 product types | 76.67 | 3 product types |
| Technical maintenance | 1,733 | 47 machines | 36.87 | 24 machines |

The selected entities have event counts strictly above their relevant mean. Technical events include **Mechanical Failure, Electrical Failure and Software/Control Issue**.

The three product types selected for quality review are **Machine Tools, Metal Fittings and Packaging Units**. Material supply reviews focus on **Raw Material Delay, Component Stockout and Supplier Delay**.

These are proposed review priorities based on recorded events. Actual improvements and savings require validation after action.

---

## 👥 Team Members

1. **Mai Ahmed Mohamed Hendawy**

2. **Christine Effat William**

3. **Nagham Ahmed Gaber**

4. **Malak Mohammed Mohamed Mahmoud khater**

5. **Manar Mostafa Ibrahim**

6. **Norhan Tarek Mostafa**

---

## Roles & Responsibilities

| Team member | Responsibilities |
| --- | --- |
| Mai Ahmed Mohamed Hendawy | Downtime Problem analysis. |
| Christine Effat William | Overview and product analysis. |
| Nagham Ahmed Gaber | Downtime Problem analysis. |
| Malak Mohammed Mohamed Mahmoud khater | Overview and product analysis. |
| Manar Mostafa Ibrahim | Data cleaning, data modeling and solutions. |
| Norhan Tarek Mostafa | Solutions and improvement priorities. |

---

## 🎓 Project Supervisor

**Eng. Mahmoud Emad**

---

## 📁 Project Files

| File | Link |
| --- | --- |
| Source dataset | [manufacturing_downtime_data.xlsx](manufacturing_downtime_data.xlsx) |
| Project report | [Manufacturing_Downtime_Report.pdf](Manufacturing_Downtime_Report.pdf) |
| Presentation | [presentation.pptx](presentation.pptx) |
| Power BI project entry file | [Final project.pbip](Final%20project.pbip) |
| Project Material Files — Google Drive | [Open project files on Google Drive](https://drive.google.com/drive/folders/1MW3UJUj8yptcHjY4-K7_v5wA6_p4ReBl?usp=sharing) |

The Power BI entry file requires its matching Report and SemanticModel folders to open the complete project.

---

## Status

**In Progress — Final Submission Preparation**

The analysis, Power BI report and presentation have been prepared. The complete delivery package and repository documentation are being finalised for submission.

This project is part of the **DEPI Professional Data Analyst track**.

---

## Acknowledgments

Thanks to the **Digital Egypt Pioneers Initiative (DEPI)** and our project supervisor, **Eng. Mahmoud Emad**, for supporting Team 2 throughout this data analytics project.

