<div align="center">

# 🌾 Optimizing Fiscal capacity and Monetary to Support Inclusive Food Security in Sumatra
**Efficiency & Productivity Analysis Across 10 Sumatran Provinces (2021–2024)**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![R Markdown](https://img.shields.io/badge/Workflow-R_Markdown-165CAA?style=for-the-badge&logo=markdown&logoColor=white)](https://rmarkdown.rstudio.com/)
[![Methods](https://img.shields.io/badge/Methods-DEA_%7C_Malmquist_Productivity_Index-0F766E?style=for-the-badge)]()
[![GitHub](https://img.shields.io/badge/Author-@qorinulhuda-181717?style=for-the-badge&logo=github)](https://github.com/qorinulhuda)

---

**Compiled by:** **Qorinul Huda**  
**Scope:** 10 Provinces in Sumatra (`2021–2024`)

</div>

---

## 📌 Introduction & Research Overview

Inclusive food security is a strategic issue for national development, particularly amid global economic dynamics and challenges in food distribution. This study aims to analyze the efficiency and productivity of fiscal and monetary capacity in supporting inclusive food security across **ten provinces in Sumatra** during the **2021–2024** period.

Combining a **descriptive multivariate approach**, **Data Envelopment Analysis (DEA)**, and the **Malmquist Productivity Index (MPI)**, this repository provides the dataset and reproducible R Markdown workflow used to evaluate how fiscal transfers and price stability translate into agricultural and food security outcomes, and to formulate recommendations for stronger governance efficiency and agricultural digitalization.

---

## 📊 Model Variables (*DEA & MPI Specification*)

| Role | Indicator / Variable | Description |
| :--- | :--- | :--- |
| **Fiscal Input** | Revenue Sharing Funds (**DBH**) | Intergovernmental fiscal transfer based on resource/revenue sharing |
| **Fiscal Input** | General Allocation Funds (**DAU**) | Equalization transfer supporting regional fiscal capacity |
| **Fiscal Input** | Special Allocation Funds (**DAK**) | Targeted transfer for priority regional physical/non-physical programs |
| **Monetary Input** | **Inflation** | Indicator of price stability and inflationary cost/consumption pressures |
| **Output** | **Agricultural GRDP** | Regional economic value added from the agricultural sector |
| **Output** | Farmers' Terms of Trade (**NTP**) | Indicator of farmers' purchasing power and welfare |
| **Output** | Food Security Index (**IKP**) | Composite measure of food availability, access, and utilization |
| **Output** | **Rice Production** | Physical output of the primary staple food crop |

---

## 🔍 Key Empirical Findings

* **Static Efficiency (DEA):** Average efficiency scores reach **0.978** under Constant Returns to Scale (**CRS**) and **0.992** under Variable Returns to Scale (**VRS**), with **six provinces** operating efficiently and **four provinces** remaining suboptimal.
* **Productivity Dynamics (MPI):** Productivity growth over 2021–2024 is driven more by improvements in **technical efficiency** than by **technological progress**.
* **Policy Implications:** Strengthening governance efficiency and accelerating **agricultural digitalization** are critical to achieving sustainable and inclusive food security in Sumatra.

---

## 📂 Repository Structure

```text
├── Dataset.xlsx                      # Panel dataset for 10 provinces in Sumatra (2021–2024)
├── Fiskal Moneter Sumatera.Rmd       # R Markdown workflow for multivariate descriptive analysis, DEA & MPI
└── README.md                         # Repository documentation
```[cite: 5]

---

## 💻 Quick Start & Reproducibility

### 1. Prerequisites
Ensure **R ($\ge 4.2.0$)** and **RStudio** are installed along with the required data processing, DEA, and Malmquist packages:

```r
# Install required packages if not already available
install.packages(c("tidyverse", "readxl", "rmarkdown", "knitr", "Benchmarking", "deaR", "psych"))
