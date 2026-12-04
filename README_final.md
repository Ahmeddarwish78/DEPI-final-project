# CDC BRFSS Analysis
### Chronic Diseases & Lifestyle Risk Factors Analysis

> DEPI Graduation Project: an end-to-end healthcare analytics solution built on the **CDC Behavioral Risk Factor Surveillance System (BRFSS) 2024** survey data.

![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy-047954)
![SQL Server](https://img.shields.io/badge/Microsoft-SQL%20Server-336EA8)
![Power BI](https://img.shields.io/badge/Microsoft-Power%20BI-D7B119)

---

## Table of Contents
1. [Overview](#overview)
2. [Problem Statement](#problem-statement)
3. [Solution & Workflow](#solution--workflow)
4. [Dataset](#dataset)
5. [Data Model (Conceptual)](#data-model-conceptual)
6. [Dashboard Pages](#dashboard-pages)
7. [Statistical Methods](#statistical-methods)
8. [Data Quality & Limitations](#data-quality--limitations)
9. [Tech Stack](#tech-stack)
10. [Validation Areas](#validation-areas)
11. [Deliverables](#deliverables)
12. [Team](#team)

---

## Overview
Public health surveys contain valuable information about chronic diseases, lifestyle habits and demographics. This project transforms raw BRFSS 2024 survey responses into structured, analysis-ready data and an interactive four-page Power BI dashboard, supporting a better understanding of chronic diseases and their associated factors.

## Problem Statement
Understanding the relationships between chronic diseases, lifestyle and demographics requires structured analysis rather than examining each condition independently. The project explores:

- The prevalence of chronic diseases
- The coexistence of multiple chronic conditions (multimorbidity)
- Differences in prevalence across demographic groups
- Associations between lifestyle factors and health outcomes
- Relationships and overlapping patterns between chronic diseases

## Solution & Workflow

```
CDC BRFSS 2024  →  Data Decoding  →  Python Data Cleaning  →  SQL Server Data Modeling  →  Power BI Dashboard
```

| Stage | Description |
|---|---|
| 1. Data Decoding | Translate cryptic survey codes into readable labels using the BRFSS codebook |
| 2. Data Cleaning | Python (Pandas, NumPy): missing values, invalid and refused answers, inconsistent coding |
| 3. Database Modeling | SQL Server: structured relational model (fact and dimension architecture) |
| 4. Dashboard | Power BI: four-page interactive report with KPIs and DAX measures |

## Dataset
| Item | Value |
|---|---|
| Source | CDC, Behavioral Risk Factor Surveillance System (BRFSS) 2024 |
| File | `LLCP2024XPT` |
| Records | 457,670 (each row = one survey respondent) |
| Variables | 301 (each column = a survey variable or response) |

## Data Model (Conceptual)
> Documented **conceptual** design of the analytical model.

- **Fact tables:** Fact Respondents; Fact Disease (separate disease-level structure where implemented)
- **Dimension tables:** Dim Age, Dim Gender, Dim State, Dim Disease, Dim Date, Dim Lifestyle

Dimensions describe who, where, when and lifestyle for each respondent; fact tables connect to them conceptually.

## Dashboard Pages

### 1. Overview: demographic analysis
- **KPIs:** Number of Respondents, Number of States, Average Age, Retired Respondents, Married Respondents
- **Visuals:** Monthly Survey Responses, Respondents by Age Group, Age Group Distribution by Employment Status, Population Pyramid by Age & Gender
- **Variables:** `_STATE`, `SEXVAR`, `_AGE80`, `MARITAL`, `EMPLOY1`, `SEQNO`, `FMONTH`, `IDATE`

### 2. Chronic Diseases: prevalence and burden
- **KPIs:** Patients with Disease, Total Diagnoses, Disease Prevalence, Multimorbidity Rate, Average Conditions per Patient
- **Visuals:** Confirmed Cases by Disease & Gender, Disease Prevalence Across Life Stages, Income Inequality (Prevalence), Depression & Brain Memory Loss, Multimorbidity Distribution

| Variable | Disease |
|---|---|
| `HAVARTH4` | Arthritis |
| `DIABETE4` | Diabetes |
| `CHCCOPD3` | COPD |
| `CHCOCNC1` | Other Cancer |
| `CHCSCNC1` | Skin Cancer |
| `ADDEPEV3` | Depression |
| `CHCKDNY2` | Kidney Disease |
| `CVDINFR4` | Heart Attack |
| `CVDCRHD4` | Coronary Heart Disease |
| `CVDSTRK3` | Stroke |
| `ASTHMA3` | Lifetime Asthma |

### 3. Lifestyle: risk factors and health outcomes
- **KPIs:** High Lifestyle Risk, Obesity Rate, Smoking Rate, Inactivity Rate, Cost Barrier
- **Visuals:** Cumulative Lifestyle Risks vs. Disease Burden, BMI & Physical Activity vs. Unhealthy Physical Days, Smoking Status vs. Disease Burden, Depression Across Risk Factors, Cost Barrier by Disease & Insurance
- **Variables:** `WEIGHT2`, `HEIGHT3`, `_BMI5`, `_BMI5CAT`, `SMOKE100`, `SMOKDAY2`, `_SMOKER3`, `ECIGNOW3`, `EXERANY2`, `_TOTINDA`, `PHYSHLTH`, `MENTHLTH`, `MEDCOST1`

### 4. Relationships: disease coexistence and associations
Dynamic selection of **Disease A, Disease B and Disease C**.
- **KPIs:** Co-occurrence %, Conditional Prevalence %, Crude OR, Prevalence Gap, All 3 Diseases %
- **Visuals:** Combination Count by Combination, Pairwise Prevalence Gap & Crude OR, Chronic Disease Associations Heatmap

## Statistical Methods

| Measure | Formula |
|---|---|
| Co-occurrence | `(A and B) / Total Respondents × 100` |
| Conditional Prevalence | `P(B\|A) = (A and B) / A × 100` |
| Crude Odds Ratio | `OR = (a × d) / (b × c)` |
| Prevalence Gap | `P(B\|A) − P(B\|Not A)` |

**Interpretation notes**
- Crude odds ratios are **unadjusted** measures.
- Results describe **statistical associations**, not causation.

## Data Quality & Limitations
- **Missing values:** Yes, No, Don't Know, Refused and Missing are kept distinct; non-Yes answers are never treated as No.
- **Survey design:** BRFSS uses a complex design (`_LLCPWT` final weight, `_STSTR` stratum, `_PSU` primary sampling unit). Weighted estimates should be considered for population-level prevalence.
- **Self-reported data:** BRFSS is a self-reported survey; interpret findings with its design and reporting limitations in mind.

## Tech Stack
| Tool | Role |
|---|---|
| **Python** (Pandas, NumPy) | Data decoding, cleaning, missing-value handling, transformation, dataset preparation |
| **Microsoft SQL Server** | Relational database, data organization, modeling, analytical data preparation |
| **Microsoft Power BI** | Interactive dashboards, KPIs, DAX calculations, visualization, reporting |

## Validation Areas
Data cleaning · database structure · dashboard interactions · KPI calculations · filters and slicers · statistical formulas · missing-value handling.

## Deliverables
1. **Data Preparation:** decoded and cleaned BRFSS dataset
2. **Database:** SQL Server database with fact and dimension architecture
3. **Analytics:** DAX measures, KPI calculations, prevalence, lifestyle and relationship analysis
4. **Visualization:** four-page interactive Power BI dashboard

## Team
**Instructor:** Kirolos Girgis

| # | Name | ID |
|---|---|---|
| 1 | Ahmed Ehab Mohamed Darwish | 21119420 |
| 2 | Mohamed Ali Mohamed Elsheikh | 21155265 |
| 3 | Nourhan Ahmed Gheit AbdElzaher | 21140331 |
| 4 | Eyad Esmail Youssef Esmail | 21076408 |
| 5 | Doaa Ayman Mohamed Morgan | 21176914 |
| 6 | Ahmed Wageh AbdElzaher Abogeba | 21167757 |

All team members contributed collaboratively, with responsibilities distributed equally.

---
*Data source: CDC BRFSS 2024. This project is for educational purposes (DEPI Graduation Project).*
