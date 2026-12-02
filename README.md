# Manufacturing Downtime Analysis

### DEPI Final Project — Team 2

<p align="center">
  <a href="#project-overview">
    <img src="assets/analytics-banner.gif" alt="Manufacturing Downtime Analysis — Team 2 — animated analysis workflow with fixed dataset values" width="100%" />
  </a>
</p>

[![DEPI Team 2](https://img.shields.io/badge/DEPI-Team_2-7136D8?style=for-the-badge)](#team-members)
[![Power Query](https://img.shields.io/badge/Power_Query-Data_Cleaning-10847E?style=for-the-badge)](#technology-stack)
[![Power BI](https://img.shields.io/badge/Power_BI-5_Report_Pages-075DE8?style=for-the-badge)](#report-pages)
[![DAX](https://img.shields.io/badge/DAX-37_Measures-19364D?style=for-the-badge)](#project-workflow)

<p align="center">
  <a href="#project-overview"><img alt="Explore overview" src="https://img.shields.io/badge/01-Overview-075DE8?style=for-the-badge&amp;labelColor=061B55" /></a>
  <a href="#kpis"><img alt="Explore KPIs" src="https://img.shields.io/badge/02-KPIs-7136D8?style=for-the-badge&amp;labelColor=061B55" /></a>
  <a href="#dataset-overview"><img alt="Explore dataset" src="https://img.shields.io/badge/03-Dataset-00A88F?style=for-the-badge&amp;labelColor=061B55" /></a>
  <a href="#project-workflow"><img alt="Explore workflow" src="https://img.shields.io/badge/04-Workflow-075DE8?style=for-the-badge&amp;labelColor=061B55" /></a>
  <a href="#team-members"><img alt="Explore team" src="https://img.shields.io/badge/05-Team-7136D8?style=for-the-badge&amp;labelColor=061B55" /></a>
  <a href="#project-files"><img alt="Explore files" src="https://img.shields.io/badge/06-Files-00A88F?style=for-the-badge&amp;labelColor=061B55" /></a>
</p>

## Project Overview

- Manufacturing downtime affects production continuity, repair costs and recorded production output.
- This project analyses **4,200 recorded downtime events** from **2023–2024**, covering **4 plants, 12 production lines, 47 machines and 6 product types**.
- Using **Power Query and Power BI**, we prepared the data, built a star schema, created DAX measures and developed a five-page interactive report.
- The analysis identifies unplanned downtime drivers and proposes review priorities for operator training, product quality, equipment maintenance and material availability.

<a id="kpis"></a>
<details open>
<summary><strong>📊 KPI Snapshot — explore the numbers</strong></summary>

| KPI | Full-dataset value |
| :--- | ---: |
| Recorded downtime events | **4,200** |
| Recorded event hours | **4,330.42 h** |
| Recorded repair cost | **€2,051,255.96** |
| Recorded units lost | **387,929** |
| Average event duration | **61.86 min** |
| Unplanned events | **3,039** |
| Unplanned share of event counts | **72.36%** |

> **Scope:** Complete 2023–2024 dataset, slicers set to **All**. README numbers are a fixed snapshot; the measures inside Power BI respond to report filters.

</details>

<details>
<summary><strong>📈 Explore planned versus unplanned event counts</strong></summary>

```mermaid
pie showData
    title Recorded events by planning status
    "Unplanned" : 3039
    "Planned" : 1161
```

Unplanned events account for **3,392.48 recorded hours**, **€1,597,486.48 repair cost** and **302,887 recorded units lost**.

</details>

---

### Business Objectives

- Identify and quantify the major recorded downtime groups, categories and reasons.
- Compare event counts and downtime impact across plants, production lines, machines, shifts and product types.
- Evaluate recorded event hours, repair costs, units lost and event duration.
- Identify operators, product types and machines whose relevant event counts exceed their group mean.
- Develop an interactive Power BI report to support operational review and improvement decisions.

---

### Dataset Overview

The source Excel workbook contains **three core business tables**. Each row in the fact table represents one recorded downtime event.

### Dataset | Description

| Dataset | Rows | Description |
| :--- | ---: | :--- |
| **Fact_Downtime** | 4,200 | Event ID, date, machine, shift, operator, product type, downtime category and reason, planning status, duration, repair cost, units lost and event status. |
| **Dim_Machine** | 47 | Machine ID, plant, production line and machine type. |
| **Dim_Date** | 731 | Calendar dates with year, quarter, month, week and other date attributes. |

**Analysis period:** 1 January 2023 – 31 December 2024.

<details>
<summary><strong>🗂️ Explore the core data model</strong></summary>

```mermaid
flowchart LR
    M["Dim_Machine<br/>47 machines"] -->|"Machine ID · 1 to many"| F["Fact_Downtime<br/>4,200 events"]
    D["Dim_Date<br/>731 dates"] -->|"Date · 1 to many"| F
    classDef dimension fill:#E6F5F2,stroke:#10847E,color:#19364D;
    classDef fact fill:#19364D,stroke:#19364D,color:#FFFFFF;
    class M,D dimension;
    class F fact;
```

Dimension filters flow to the fact table. Additional measure and date-helper tables sit outside this core business model.

</details>

---

### Project Workflow

The three-week work plan organises the project into preparation, analysis and reporting stages.

```mermaid
flowchart LR
    A["Excel workbook<br/>3 sheets"] --> B["Power Query<br/>Clean and validate"]
    B --> C["Star schema<br/>3 core tables"]
    C --> D["DAX<br/>37 measures"]
    D --> E["Power BI<br/>5 report pages"]
    classDef blue fill:#E8F0FE,stroke:#075DE8,color:#19364D;
    classDef teal fill:#E6F5F2,stroke:#10847E,color:#19364D;
    classDef purple fill:#F1EAFE,stroke:#7136D8,color:#19364D;
    class A,C blue;
    class B,E teal;
    class D purple;
```

<details open>
<summary><strong>Week 1 — Data Modeling, Cleaning &amp; Preprocessing</strong></summary>

- Import the three sheets and promote the first row to column headers.
- Assign appropriate date, number, text and logical data types.
- Remove repeated fact-table attributes already supplied by the date and machine dimensions.
- Reclassify **five Scheduled Inspection events** from Unplanned to Planned.
- Validate unique event IDs, machine keys and complete date and machine matches.
- Create the core relationships and calculated downtime groups and duration bands.
- Retain the **478 blank Resolution Time values** associated with Pending or In Progress records.

**Tools:** Power Query and Power BI Desktop.

### Deliverables:

- Cleaned, validated data queries.
- Documented transformation steps.
- Core star schema and table relationships.

</details>

<details>
<summary><strong>Week 2 — Exploratory Data Analysis &amp; Business Questions</strong></summary>

- Analyse event counts, recorded hours, repair costs and units lost.
- Compare recorded downtime across plants, machines, shifts, product types and time periods.
- Identify major unplanned downtime groups, categories and reasons.
- Create **37 defined DAX measures** for overview, problem analysis and solution priorities.
- Calculate affected-entity means and identify above-mean review candidates.
- Translate findings into proposed operational actions.

**Tools:** Power BI Desktop and DAX.

### Deliverables:

- Business analysis questions and KPIs.
- DAX measures and benchmark logic.
- Analytical findings and proposed review priorities.

</details>

<a id="report-pages"></a>
<details>
<summary><strong>Week 3 — Power BI Dashboard &amp; Final Presentation</strong></summary>

- Develop five report pages with consistent formatting and navigation.
- Add slicers for the relevant date, plant and product scope.
- Enable drill-down from downtime group to category and reason.
- Present operator, quality, technical and material review priorities.
- Prepare the final report, presentation and repository documentation.

**Tools:** Power BI Desktop, Power Query, DAX and GitHub.

### Deliverables:

- Interactive Power BI report with five pages.
- Final project report.
- Final presentation.
- GitHub project documentation.

**Report pages**

| Page | Main focus |
| :--- | :--- |
| **Overview** | Dataset coverage, quarterly trends, products and shifts. |
| **Impact Overview** | Repair cost, units lost, event duration and status. |
| **Downtime Problem** | Unplanned totals, driver shares, repair costs and machine hours. |
| **Operations & Quality** | Proposed operator training and product quality reviews. |
| **Equipment & Materials** | Technical maintenance and material supply priorities. |

</details>

<a id="project-files"></a>
<details open>
<summary><strong>📁 Project Files — open the deliverables</strong></summary>

| File | Link |
| :--- | :--- |
| Source dataset | [manufacturing_downtime_data.xlsx](manufacturing_downtime_data.xlsx) |
| Project report | [Manufacturing_Downtime_Report.pdf](Manufacturing_Downtime_Report.pdf) |
| Presentation | [presentation.pptx](presentation.pptx) |
| Power BI project entry file | [Final project.pbip](Final%20project.pbip) |

**Power BI package:** the `.pbip` entry file requires its matching `.Report` and `.SemanticModel` folders. Add these folders, or provide a complete `.pbix` file or a download link to the full project, before final submission.

</details>

---

### Technology Stack

- **Power Query:** Data importing, cleaning, transformation and validation.
- **Power BI Desktop:** Data modeling, interactive visuals, slicers, drill-down and page navigation.
- **DAX:** KPIs, unplanned-event shares, dynamic benchmarks and candidate-selection measures.
- **Excel workbook:** Source format containing the three business tables.
- **GitHub:** Project file sharing and documentation.

## Expected Business Outcomes

### The project aims to provide evidence-based recommendations for:

- Prioritising the recorded downtime drivers with the greatest frequency and impact.
- Reviewing targeted training needs for **51 operators** above the Operator Error benchmark.
- Reviewing quality checks and process settings for **3 product types** above the Quality Issue benchmark.
- Reviewing inspection, servicing and failure records for **24 machines** above the technical-event benchmark.
- Improving material availability through delivery, replenishment and supplier-record reviews.
- Improving manufacturing visibility through a consistent, interactive Power BI report.

<details>
<summary><strong>🎯 Explore the improvement priorities and benchmarks</strong></summary>

| Review area | Unplanned events | Affected entities | Mean events | Above-mean priorities |
| :--- | ---: | :--- | ---: | :--- |
| Operator Error | 393 | 116 operators | 3.39 | **51 operators** |
| Quality Issue | 460 | 6 product types | 76.67 | **3 product types** |
| Technical events | 1,733 | 47 machines | 36.87 | **24 machines** |

<details>
<summary><strong>👤 Operator training — 51 candidates</strong></summary>

- **Benchmark:** 393 events ÷ 116 affected operators = **3.39 events**.
- **Selection:** strictly above the mean; at least **4 events** in the full dataset.
- **Shortlist:** 51 operators associated with **246 Operator Error events**.
- **Proposed action:** validate the selected records and review targeted training needs.

</details>

<details>
<summary><strong>📦 Product quality — 3 types to review</strong></summary>

**Benchmark:** 460 events ÷ 6 product types = **76.67 events**.

| Product type | Quality Issue events |
| :--- | ---: |
| Machine Tools | **82** |
| Metal Fittings | **79** |
| Packaging Units | **78** |

These types account for **239 events**. Review quality checks and process settings for these types.

</details>

<details>
<summary><strong>⚙️ Technical maintenance — 24 machines</strong></summary>

- **Scope:** Unplanned Mechanical Failure, Electrical Failure and Software/Control Issue events.
- **Benchmark:** 1,733 events ÷ 47 machines = **36.87 events**.
- **Selection:** at least **37 technical events** in the full dataset.
- **Shortlist:** 24 machines associated with **1,002 technical events**.
- **Proposed action:** review inspection, servicing and failure records.

</details>

<details>
<summary><strong>🚚 Material supply — 416 unplanned events</strong></summary>

| Material Shortage reason | Events | Share |
| :--- | ---: | ---: |
| Raw Material Delay | **147** | **35.34%** |
| Component Stockout | **146** | **35.10%** |
| Supplier Delay | **123** | **29.57%** |

Review delivery, replenishment and supplier records. Rounded shares can sum to **100.01%**.

</details>

Entities are selected when their event count is **strictly above the underlying mean**. These shortlists respond to the selected report scope.

</details>

All findings are based on recorded events. The proposed priorities support investigation and pilot actions; they do not establish individual fault, confirmed causes or guaranteed savings. Forecasting and quantified recovery estimates are outside the implemented project scope.

---

### Team Members

<div dir="ltr">

Mai Ahmed Mohamed Hendawy<br/>
Christine Effat William<br/>
Nagham Ahmed Gaber<br/>
Malak Mohammed Mohamed Mahmoud khater<br/>
Manar Mostafa Ibrahim<br/>
Norhan Tarek Mostafa

</div>

<details>
<summary><strong>👥 Roles &amp; Responsibilities</strong></summary>

| Workstream | Team members |
| :--- | :--- |
| **Data Cleaning & Modeling** | Manar Mostafa Ibrahim |
| **Overview & Product Analysis** | Christine Effat William<br/>Malak Mohammed Mohamed Mahmoud khater |
| **Downtime Problem Analysis** | Mai Ahmed Mohamed Hendawy<br/>Nagham Ahmed Gaber |
| **Solutions & Improvement Priorities** | Norhan Tarek Mostafa<br/>Manar Mostafa Ibrahim |

</details>

### Project Supervisor | Eng. Mahmoud Emad

### Status: In Progress

The analysis, Power BI report and presentation have been prepared. Repository documentation and the complete Power BI delivery package are being finalised for submission.

This project is being developed as part of the **DEPI Professional Data Analyst track**.

### Acknowledgments

Thanks to the **Digital Egypt Pioneers Initiative (DEPI)** and our project supervisor, **Eng. Mahmoud Emad**, for supporting Team 2 throughout the data analytics learning journey.
