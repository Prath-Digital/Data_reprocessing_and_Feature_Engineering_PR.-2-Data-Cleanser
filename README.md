# Data Cleanser 📊

## Overview

This is a student project for **Data Preprocessing and Feature Engineering**. The goal is to clean a synthetic healthcare dataset by handling missing values and treating outliers so it becomes suitable for downstream machine learning.

## Project Tasks

### Part A: Handling Missing Values 🧹
- Identify missing values and provide a summary report.
- Apply multiple imputation techniques:
  - Simple Imputer (numerical and categorical)
  - Most frequent imputation
  - Missing indicator + random sample imputation
  - KNN imputer
  - MICE (Iterative Imputer)

### Part B: Handling Outliers ⚠️
- Detect and treat outliers using:
  - Z-score method
  - IQR method
  - Percentile capping
  - Winsorization (conceptually)
- Compare dataset shape and summary before vs after outlier treatment.

### Part C: Final Clean Dataset ✅
- Present a cleaned dataset with missing values and outliers handled.
- Provide a brief report explaining:
  - Which imputation strategy worked best.
  - Which outlier method preserved data quality best.
  - How the cleaning improved dataset usability.

## Dataset Structure

The dataset contains patient health records with the following fields:
- `patient_id`
- `age`
- `gender`
- `region`
- `bmi`
- `blood_pressure`
- `cholesterol`
- `glucose`
- `disease_risk`

## Files Included 📁
- `project.ipynb` — Jupyter Notebook with implementation.
- `patient_health_records.csv` — Generated dataset used for cleaning.
- `README.md` — Project description and instructions.
- `LICENSE` — Project license.

## How to Run

1. Open `project.ipynb` in Jupyter Notebook.
2. Run each notebook cell in order.
3. Review the missing value imputation and outlier treatment sections.
4. Inspect the final cleaned dataset and summary outputs.

## Submission Details 🎓
- Submission type: Student project
- Focus: Data preprocessing, imputation, outlier handling, and dataset readiness for machine learning.

## License 📜
This project is released under the MIT License. See the `LICENSE` file for details.
