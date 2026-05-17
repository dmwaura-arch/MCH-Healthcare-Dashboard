# Maternal & Child Health (MCH) Analytics Dashboard

## Project Overview

This project presents an end-to-end healthcare analytics workflow focused on Maternal & Child Health (MCH) data. The project involved data cleaning, feature engineering, exploratory data analysis (EDA), and dashboard development using Python and Power BI.

The goal of the project was to transform raw healthcare data into actionable insights that support understanding of maternal risk factors, neonatal outcomes, and delivery trends.

---

# Objectives

The project aimed to:

* Clean and standardize raw healthcare data
* Handle missing values and inconsistent categories
* Engineer clinically meaningful features
* Explore maternal and neonatal outcome patterns
* Build interactive Power BI dashboards for healthcare storytelling

---

# Tools & Technologies Used

* Python

  * Pandas
  * NumPy
* Power BI
* DAX
* Canva
* Git & GitHub

---

# Data Cleaning Process

The dataset underwent extensive preprocessing and cleaning, including:

## Handling Missing Values

* Numerical columns cleaned using median imputation
* Categorical columns cleaned using standardized categories such as "Unknown"

## Standardizing Categorical Variables

Examples:

* Yes/No inconsistencies
* Delivery mode inconsistencies
* Gender inconsistencies
* Uppercase/lowercase mismatches

## Handling Invalid Values

Examples:

* Negative ANC visits
* Zero gestational age
* Zero blood pressure values
* Unrealistic birth weights

## Datatype Conversion

* Admission dates converted into datetime format
* Numerical columns converted into appropriate numeric datatypes

## Duplicate Removal

Duplicate records were identified and removed.

---

# Feature Engineering

The following analytical features were created:

| Feature               | Description                                 |
| --------------------- | ------------------------------------------- |
| Age_Group             | Maternal age categories                     |
| Gestation_Category    | Preterm, Term, Post-term classification     |
| Birth_Weight_Category | Low Birth Weight, Normal Weight, Macrosomia |
| BP_Category           | Normal, Elevated, Hypertension              |
| Anaemia_Status        | Anaemic vs Normal haemoglobin               |

---

# Exploratory Data Analysis (EDA)

Key analyses performed included:

* Delivery mode trends by maternal age
* NICU admission patterns by gestational age
* Relationship between blood pressure and PPH
* Birth weight outcome analysis
* Maternal anaemia analysis
* Gestational outcome analysis

---

# Key Insights

## 1. Advanced Maternal Age and C-Section Deliveries

Advanced maternal age mothers showed the highest proportion of Caesarean deliveries.

## 2. Preterm Birth and NICU Admissions

Preterm babies had the highest proportion of NICU admissions.

## 3. Low Birth Weight Burden

A substantial proportion of newborns were classified as low birth weight.

## 4. Maternal Blood Pressure and PPH

Women in the elevated blood pressure category showed increased proportions of postpartum hemorrhage.

## 5. Maternal Anaemia

The dataset demonstrated a high prevalence of maternal anaemia.

---

# Dashboard Pages

## 1. Overview Dashboard

Provides high-level insights into:

* Total deliveries
* Delivery trends
* Maternal age distribution
* Gestational outcomes
* Birth weight distribution

## 2. Maternal Health Dashboard

Focuses on:

* Anaemia
* Hypertension
* PPH
* Eclampsia
* Delivery mode analysis

## 3. Neonatal Outcomes Dashboard

Focuses on:

* NICU admissions
* Birth weight outcomes
* Gestational outcomes
* Neonatal risk indicators

---

# Dashboard Screenshots

## Overview Dashboard

<img width="891" height="498" alt="Overview" src="https://github.com/user-attachments/assets/28a4b970-e6bf-42fe-aa50-dcd50dc4806a" />


## Maternal Health Dashboard

<img width="902" height="497" alt="Maternal Health" src="https://github.com/user-attachments/assets/2f86dc21-68a4-4325-aab1-4d05246a866d" />


## Neonatal Outcomes Dashboard

<img width="866" height="485" alt="Neonatal Outcome" src="https://github.com/user-attachments/assets/0b50bb85-1ecc-4269-9f72-cf5a1376daef" />


---

# Project Structure

```text
MCH-Healthcare-Dashboard/
│
├── data/
│   ├── raw_dataset.csv
│   └── MCH_Final_Cleaned_Dataset.csv
│
├── notebooks/
│   └── data_cleaning_analysis.ipynb
│
├── dashboard/
│   └── MCH_Dashboard.pbix
│
├── screenshots/
│   ├── overview_dashboard.png
│   ├── maternal_dashboard.png
│   └── neonatal_dashboard.png
│
└── README.md
```

---

# Conclusion

This project demonstrates a complete healthcare analytics workflow from raw data preprocessing to dashboard storytelling. It highlights the importance of data cleaning, exploratory analysis, and visualization in generating meaningful healthcare insights.

---

# Author

Daisy Wambui Mwaura
