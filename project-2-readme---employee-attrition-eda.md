# 👥 Employee Attrition & Workforce Analytics – EDA

Exploratory Data Analysis of the **IBM HR Analytics** dataset to uncover key drivers behind employee turnover, built with **Python**.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Plots-11557C) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## 📌 Project Overview

* **Dataset:** [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
* **Size:** **1,470 employees × 35 columns** (`int64`: 26, `object`: 9)
* **Data Quality:** `0.0%` missing values, `0` duplicates.
* **Overall Attrition Rate:** **16.12%** (237 left, 1,233 stayed)

---

## 🔄 Analytical Pipeline

```mermaid
flowchart LR
    A[1. Load & Inspect<br/>1,470 rows x 35 cols] --> B[2. Data Quality Check<br/>0% nulls, 0 duplicates]
    B --> C[3. Attrition Overview<br/>Overall & Dept counts]
    C --> D[4. Workplace Factors<br/>Overtime, Income, JobSat]
    D --> E[5. Distribution Plots<br/>Age & Income histograms]
    E --> F[6. Retention Strategy<br/>Actionable HR fixes]
```

---

## 📊 Key Findings & Visualizations

### 1. Attrition Breakdown (Stayed vs. Left)

```mermaid
pie showData
    title Overall Workforce Attrition
    "Stayed (83.88%)" : 1233
    "Left (16.12%)" : 237
```

### 2. Attrition Rate by Key Factors (%)

Employees working **overtime** leave at nearly **3×** the rate of non-overtime staff, and low **job satisfaction** doubles turnover risk.

```mermaid
xychart-beta
    title "Attrition Rate by Key Risk Factors (%)"
    x-axis ["Overall", "No Overtime", "Overtime", "JobSat 1", "JobSat 4"]
    y-axis "Attrition Rate (%)" 0 --> 35
    bar [16.12, 10.44, 30.53, 22.84, 11.33]
```

---

## 📈 Key Results Summary

| Measure | Value |
| --- | --- |
| Overall Attrition Rate | **16.12%** (237 of 1,470) |
| Overtime: Yes vs. No | **30.53%** vs. 10.44% |
| Median Income: Left vs. Stayed | **\$3,202.0** vs. \$5,204.0 |
| Mean Income: Left vs. Stayed | **\$4,787.09** vs. \$6,832.74 |
| Job Satisfaction: Level 1 vs. Level 4 | **22.84%** vs. 11.33% |
| Highest Departure Dept (Count) | **Research & Development** (133) |
| Top Departure Role (Count) | **Laboratory Technician** (62) |
| Mean Distance: Left vs. Stayed | **10.63** vs. 8.92 |

## 💡 Recommendations

1. **Manage Overtime Workload:** Monitor and cap chronic overtime, especially in high-attrition roles (`Laboratory Technician`, `Sales Executive`, `Sales Representative`).
2. **Targeted Compensation Review:** Benchmark salaries for lower-income brackets (`$2,275–$3,500`) where turnover risk is highest.
3. **Improve Job Satisfaction & Engagement:** Conduct stay interviews and career-path reviews for employees reporting `JobSatisfaction == 1` or poor `WorkLifeBalance`.
4. **Flexible / Hybrid Work Options:** Offer remote or flexible commuting support for employees with longer `DistanceFromHome`.

## 🛠️ How to Run

1. Download `WA_Fn-UseC_-HR-Employee-Attrition.csv` from Kaggle and place it in this folder.

2. Install libraries:

   ```bash
   pip install pandas matplotlib jupyter
   ```

3. Open and run all cells in `Project-02.ipynb`.

## 📂 Repository Files

* `Project-02.ipynb` — Full Python EDA notebook
* `WA_Fn-UseC_-HR-Employee-Attrition.csv` — Source dataset

---

## Author

**Mohamed Riyaz** | [GitHub](https://github.com/MOHAMEDRIYAZ31) | [Email](mailto:riyaz312005@gmail.com)