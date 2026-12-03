# 🎓 III ECE Semester Performance & Backlog Analysis Dashboard

> **End-to-end Education Analytics project transforming raw multi-header examination records (`443` rows) into an interactive Power BI Executive Dashboard (`436` validated students across `2` departments, `6` sections, and `5` core theory subjects) to pinpoint academic bottlenecks, backlog risk cohorts, and section-level performance gaps.**

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-Data%20Cleaning-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20KPIs-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-Unpivot%20%26%20ETL-107C41?style=for-the-badge)

---

## 📊 Executive Summary & Cohort KPIs

| Metric | Overall Cohort | DEPT-1 (`ECE-A, B, C`) | DEPT-2 (`ECE-D, E, F`) |
| :--- | :---: | :---: | :---: |
| **Validated Students** | **436** *(from 443 raw)* | **216** | **220** |
| **Overall Pass Rate** *(0 Backlogs)* | **78.44%** *(342 students)* | **81.94%** *(177 students)* | **75.00%** *(165 students)* |
| **Backlog Students** *(≥1 Fail)* | **94** *(21.56%)* | **39** *(18.06%)* | **55** *(25.00%)* |
| **Total Subject Failures** | **217** | **81** | **136** |
| **Average SGPA** | **6.85** | **7.02** | **6.68** |
| **Highest SGPA** | **9.24** | **9.24** | **9.05** |
| **Primary Failure Subject** | **ECA** *(65 fails / 29.95%)* | **AC** *(27 fails / 33.33%)* | **ECA** *(42 fails / 30.88%)* |

---

## 🖼️ Interactive Dashboard Showcase

### 1. Overall ECE Cohort View (Both Departments — 436 Students)
![Overall Both ECE Departments](Visualize/Overall%20both%20ECE%20Departments.png)

### 2. Department Drill-Down Comparison (`DEPT-1` vs. `DEPT-2`)

| DEPT-1 Overview (`81.94%` Pass Rate \| `39` Backlog Students) | DEPT-2 Overview (`75.00%` Pass Rate \| `55` Backlog Students) |
| :---: | :---: |
| ![Department-1 Overview](Visualize/Department-1%20Overview.png) | ![Department-2 Overview](Visualize/Department-2%20Overview.png) |

> **Interactive Experience:** Open [`Analysis_Report/ECE_Sem_Analysis.pbix`](Analysis_Report/ECE_Sem_Analysis.pbix) in Power BI Desktop to slice dynamically by **Department** (single-select) and **Section** (`ECE-A` through `ECE-F`), and cross-filter all visuals.

---

## 🎯 Business Problem

University semester result sheets are typically exported in wide, presentation-formatted spreadsheets with merged multi-row headers, interleaved grade/credit columns, and placeholder entries (`-`). In that raw format, Academic Deans and Heads of Department cannot easily answer:
1. **Which core subjects** drive the majority of student backlogs?
2. **Which sections or departments** are statistical outliers dragging down overall pass rates?
3. **How severe is backlog clustering** (single-subject slips vs. multi-subject at-risk students)?

---

## 🔍 Key Analytical Insights

### 1. Pareto Bottleneck: 3 Subjects Drive 78.80% of All Failures
Out of **217 total subject failures** across the 5 core theory courses (`ECA`, `AC`, `EWTL`, `LCS`, `MEFA`):
* **ECA** is the #1 bottleneck with **65 failures** (**29.95%** of all failures; **14.91%** student fail rate).
* **AC** ranks #2 with **54 failures** (**24.88%** share; **12.39%** fail rate).
* **EWTL** ranks #3 with **52 failures** (**23.96%** share; **11.93%** fail rate).
* **LCS** (`28` failures, **93.58%** pass rate) and **MEFA** (`18` failures, **95.87%** pass rate) show strong student mastery.

### 2. Department Divergence: DEPT-2 Trails DEPT-1 by 6.94 Percentage Points
* **DEPT-1** achieves an **81.94%** pass rate (`7.02` avg SGPA, `81` total subject failures), with **AC** (`27` failures, `33.33%` share) as its top failure driver.
* **DEPT-2** drops to a **75.00%** pass rate (`6.68` avg SGPA, `136` total subject failures — **67.9% more failures** than DEPT-1), driven heavily by **ECA** (`42` failures, `30.88%` share) and **EWTL** (`36` failures, `26.47%` share).

### 3. Section-Level Outlier: `ECE-D` Accounts for Half of DEPT-2's Backlogs

| Department | Section | Students | Pass Rate | Backlog Students | Backlog Share (Cohort) | Avg SGPA |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **DEPT-1** | `ECE-A` | 72 | 79.17% | 15 | 15.96% | 7.01 |
| **DEPT-1** | `ECE-B` | 72 | 84.72% | 11 | 11.70% | 7.20 |
| **DEPT-1** | `ECE-C` | 72 | 81.94% | 13 | 13.83% | 6.86 |
| **DEPT-2** | `ECE-D` | 73 | **61.64%** | **28** | **29.79%** | **6.14** |
| **DEPT-2** | `ECE-E` | 74 | 77.03% | 17 | 18.09% | 6.70 |
| **DEPT-2** | `ECE-F` | 73 | **86.30%** | **10** | **10.64%** | **7.21** |

* **Top Performing Section:** `ECE-F` (**86.30%** pass rate, `7.21` avg SGPA) outperforms the cohort average by **+7.86 pp**.
* **Critical Intervention Target:** `ECE-D` (**61.64%** pass rate, `6.14` avg SGPA) has **28 backlog students** — **50.91% of all backlog students in DEPT-2** and nearly **30% of the entire cohort's backlog students**.

### 4. Backlog Severity & SGPA Distribution
* **Backlog Load (`94` Students):** `36` students (`38.30%`) have **1 backlog** (high probability of quick clearance), `24` (`25.53%`) have **2 backlogs**, `13` (`13.83%`) have **3 backlogs**, `11` (`11.70%`) have **4 backlogs**, and **`10` students (`10.64%`) failed all 5 core subjects**.
* **SGPA Distribution (`436` Students):** `88` students (`20.18%`) sit in the **`8–10`** bin, `261` (`59.86%`) in **`6–8`**, `57` (`13.07%`) in **`4–6`**, and `30` (`6.88%`) **`< 4`**.

---

## 💡 Actionable Recommendations

1. **Prioritize Targeted Remediation in `ECE-D`:** Deploy structured peer-mentoring and extra tutorial hours in `ECE-D`, pairing faculty/top-tier mentors from high-performing `ECE-F` (`86.30%` pass) and `ECE-B` (`84.72%` pass) cohorts.
2. **Tailor Subject Clinics by Department:** Focus `DEPT-1` remedial sessions on **AC** (`33.33%` of DEPT-1 failures) and `DEPT-2` sessions on **ECA** & **EWTL** (`57.35%` combined share of DEPT-2 failures).
3. **Triage At-Risk Student Tiers:**
   * *Quick-Win Cohort (`36` students with 1 backlog):* Provide targeted supplementary exam bootcamps to lift the cohort pass rate from **78.44% to 86.70%**.
   * *High-Risk Cohort (`21` students with 4–5 backlogs):* Trigger early academic counseling and attendance/assessment monitoring.

---

## 🛠️ Data Pipeline & Power BI Architecture

This project follows a structured 3-stage analytics workflow:

### Stage 1 — Raw Data Audit ([`Book1 III ECE Backlogs.xlsx`](Datasets/Raw_Data/Book1%20III%20ECE%20Backlogs.xlsx))
* **Raw Schema:** `443` student rows with a 2-row merged header (`Row 1` subject titles, `Row 2` `"Credits"`), interleaved grade and credit columns across 9 courses (`ECA LAB`, `ECA`, `AC`, `Soft Skill`, `LCS`, `EWTL`, `SSLAB`, `DTI`, `MEFA`), `SGPA`, and `Total Credits` (e.g., `21/21`, `12.5/21.5`).
* **Data Quality Issues Resolved:** Identified and excluded **7 incomplete/absent records** (`-` placeholders across all subject columns) so pass-rate and SGPA metrics were not distorted.

### Stage 2 — Cleaning & Feature Engineering ([`SEM_ANALYSIS.xlsx`](Datasets/Cleaned_Data/SEM_ANALYSIS.xlsx))
* **Standardized Tabular Dataset:** `436` validated rows × `19` flat columns focused on the **5 core theory subjects** (`ECA`, `AC`, `LCS`, `EWTL`, `MEFA`).
* **Calculated Columns & Business Logic:**
  * Mapped organizational hierarchy (`Department`: `DEPT-1` / `DEPT-2`; `Section`: `ECE-A` to `ECE-F`).
  * Derived per-subject `PASS` / `FAIL` status flags alongside letter grades (`S, A, B, C, D, E, F`).
  * `BACKLOGS_COUNT`: `=COUNTIF(F2:O2,"FAIL")`
  * `BACKLOGS_OR_NOT`: Binary status (`NO_BACKLOGS` vs. `BACKLOGS`)
  * `SGPA_Tier`: Nested conditional tiering (`High(>8.0)`, `Medium(6.0-8.0)`, `Low(<6.0)`)

### Stage 3 — Power BI Data Modeling & Visual Design ([`ECE_Sem_Analysis.pbix`](Analysis_Report/ECE_Sem_Analysis.pbix))
* **Dual-Grain Data Model:**
  * **`SEM_ANALYSIS123 (2)` (Student Grain — 1 row/student):** Powers executive KPIs (`Pass Percentage` DAX measure, `Count of Backlog Students`), `Average of SGPA by Section`, `SGPA Distribution` (`SGPA_Bin`: `8-10`, `6-8`, `4-6`, `<4`), `No of Students by No of backlogs` (excluding `BACKLOGS_COUNT = 0`), `Count of Backlog Students by Section`, and `Top SGPA Students` (Top-N filtered by `SGPA`).
  * **`SEM_ANALYSIS123` (Unpivoted Subject Grain — 1 row/student-subject):** Unpivoted subject pass/fail columns (`Subjects`, `Pass_or_fail`) powering the `Subject Failure Rate` pie chart filtered to `Pass_or_fail = "FAIL"` with dynamic share-of-failures calculation (`DIVIDE` over scoped total).

---

## 📂 Repository Structure

```text
ECE-Department-Semester-Analysis-Dashboard/
├── Analysis_Report/
│   └── ECE_Sem_Analysis.pbix                # Interactive Power BI Desktop report & data model
├── Datasets/
│   ├── Raw_Data/
│   │   └── Book1 III ECE Backlogs.xlsx      # Raw multi-header examination results (443 rows)
│   └── Cleaned_Data/
│       └── SEM_ANALYSIS.xlsx                # Cleaned & feature-engineered dataset (436 rows, 19 cols)
├── Visualize/
│   ├── Overall both ECE Departments.png     # Full cohort dashboard screenshot
│   ├── Department-1 Overview.png            # DEPT-1 (ECE-A, B, C) filtered view
│   └── Department-2 Overview.png            # DEPT-2 (ECE-D, E, F) filtered view
└── README.md                                # Project documentation & analytical report
```

---

## ▶️ How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/JuttuAbhiram/ECE-Department-Semester-Analysis-Dashboard-.git
   ```
2. **Open the dashboard:**
   Launch [`Analysis_Report/ECE_Sem_Analysis.pbix`](Analysis_Report/ECE_Sem_Analysis.pbix) in **Power BI Desktop** (free download from Microsoft).
3. **Explore interactively:**
   Use the **Department** (`DEPT-1` / `DEPT-2`) and **Section** (`ECE-A`–`ECE-F`) slicers, or click any slice/bar to cross-filter student rankings and failure breakdowns.

---

## 👨‍💻 Author & Contact

**Abhiram Juttu** — *Data Analytics & Business Intelligence Enthusiast*  
Focused on turning messy operational datasets into clean data models, DAX-driven KPIs, and decision-ready executive dashboards.

* **LinkedIn:** [linkedin.com/in/abhiram-juttu-290253291](https://www.linkedin.com/in/abhiram-juttu-290253291/)
* **GitHub:** [github.com/JuttuAbhiram](https://github.com/JuttuAbhiram)
* **Email:** [juttuabhiram@gmail.com](mailto:juttuabhiram@gmail.com)

---

⭐ *If you found this analysis and dashboard structure helpful, feel free to star the repository or connect on LinkedIn!*
