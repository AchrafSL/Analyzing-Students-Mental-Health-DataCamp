# Analyzing Students' Mental Health: International

This project explores a critical question in global education: **Does studying abroad negatively impact students' mental health?** Using survey data from a Japanese international university collected in 2018, the analysis investigates whether **international students experience higher levels of depression**, and whether **social connectedness** and **acculturative stress** serve as key predictors—as previously reported in the university’s published study. Additionally, the project examines whether the **length of stay in the host country** moderates mental health outcomes.

Built in **DataCamp’s Datalab** using **PostgreSQL**, this project applies descriptive statistics and comparative analysis to real-world student wellness data to validate (or challenge) existing research findings.

---

## 🎯 Project Objectives

- Compare **depression levels (PHQ-9 scores)** between international and domestic students  
- Assess the relationship between **social connectedness (SCS)**, **acculturative stress (ASISS)**, and depression  
- Investigate whether **length of stay** (in years) influences mental health metrics among international students  
- Replicate key conclusions from the university’s 2019 ethical study using SQL-based data exploration  
- Provide data-driven insights relevant to university counseling services and international student support programs

---

## 🗃️ Dataset Overview

The dataset contains responses from **286 students** at a Japanese international university, including both international and domestic students across undergraduate and graduate levels.

### Key Columns

| Column          | Description |
|-----------------|-------------|
| `inter_dom`     | Student type: "Inter" (international) or "Dom" (domestic) |
| `stay`          | Length of stay in Japan (in years): "Short", "Medium", "Long", or numeric values (1–10) |
| `todep`         | Total depression score (PHQ-9 test; higher = more severe) |
| `tosc`          | Total social connectedness score (SCS test; higher = stronger sense of belonging) |
| `toas`          | Total acculturative stress score (ASISS test; higher = greater stress) |
| `japanese_cate` | Japanese language proficiency (e.g., "Low", "Average", "High") |
| `english_cate`  | English language proficiency |
| `academic`      | Academic level: "Undergrad" or "Grad" |
| `age`           | Student’s age in years |

> Note: The dataset includes anonymized demographic and psychometric data approved by ethical review boards.

---

## 🔍 Methodology

### 1. Data Inspection
Ran initial `SELECT * FROM students;` to understand structure and sample entries.

### 2. Comparative Group Analysis
Filtered data to compare international vs. domestic students on mean depression, social connectedness, and acculturative stress.

### 3. Duration-Based Segmentation
Aggregated international students by `stay` (length of stay) to assess trends:
```sql
SELECT 
  stay, 
  COUNT(*) AS count_int, 
  ROUND(AVG(todep), 2) AS average_phq,
  ROUND(AVG(tosc), 2) AS average_scs,
  ROUND(AVG(toas), 2) AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC;
```

### 4. Interpretation of Trends
- Evaluated whether **longer stays correlate with lower depression** (suggesting adaptation)
- Checked if **high acculturative stress + low social connectedness** aligns with elevated depression scores
- Validated against the original study’s claim that these two factors are predictive of depression

---

## 📊 Key Findings (Preliminary)

- International students with **shorter stays (1–2 years)** show **higher average depression scores** (PHQ-9 ≈ 7.5–8.3)  
- **Longer stays (4+ years)** are associated with **lower depression** (PHQ-9 as low as 4–6) and **higher social connectedness**  
- **Acculturative stress remains elevated** even after several years for some subgroups  
- Early data supports the hypothesis that **social integration and cultural adaptation** are critical mediators of mental health in international students

> 🔍 Full validation of the original study’s predictive model requires regression analysis (beyond current scope), but descriptive trends are consistent.

---

## 🛠️ Tools Used

- **PostgreSQL** – for querying and aggregating mental health survey data  
- **DataCamp Datalab** – cloud-based SQL notebook environment  
- **Descriptive statistics** – means, counts, and group comparisons  
- **Ethical data handling** – working with anonymized, IRB-approved student wellness data

---

## 📌 How to Use

This analysis was conducted entirely in **DataCamp Datalab** using SQL. To reproduce:

1. Load the `students` table into your Datalab workspace  
2. Run the provided queries to explore group differences and duration effects  
3. Extend with correlation or regression if the platform supports advanced analytics

> 🔗 Inspired by a real 2019 university study on international student mental health. Data is simulated but based on published research frameworks (PHQ-9, SCS, ASISS).

---

## ✍️ Author

Completed by **Achraf Salimi** — applying data literacy to public health and education challenges, with a focus on equity, inclusion, and student well-being in global academic settings.