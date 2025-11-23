# Task 5 – Exploratory Data Analysis (Titanic Dataset)

## 📌 Overview
This project is part of my Data Analyst Internship tasks.  
The goal is to perform Exploratory Data Analysis (EDA) using the Titanic dataset to uncover patterns, trends, and insights using Python.

---

## 🛠 Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook (VS Code environment)

---

## 📊 Steps Performed

1. **Imported required libraries**
2. **Loaded Titanic dataset**
   - Used seaborn’s built-in dataset (no external file required)
3. **Basic Exploration**
   - `.info()`, `.describe()`, `.shape()`, missing value analysis
4. **Categorical Analysis**
   - Value counts for sex, class, survived, embarked, etc.
5. **Univariate Visualizations**
   - Histogram for Age  
   - Boxplot for Fare  
6. **Bivariate Visualizations**
   - Survival by gender (countplot)  
   - Age vs Fare (scatterplot)
7. **Multivariate Analysis**
   - Correlation Heatmap  
   - Pairplot for selected numerical columns
8. **Summary and Insights documented**

---

## 📈 Key Insights

- Female passengers had a **much higher survival rate** than males.
- Passengers in **1st class survived more** compared to 2nd and 3rd class.
- Fare values are **skewed**, indicating some very expensive tickets.
- Missing values exist in `age`, indicating need for cleaning/imputation.
- Correlations among numeric features are generally weak, showing no single strong predictor of survival alone.

---

## 📂 Files Included

| File Name | Description |
|----------|-------------|
| `EDA.ipynb` | Jupyter Notebook containing all analysis and visualizations |
| `EDA_Report.pdf` | Final exported analysis report in PDF format |
| `README.md` | Documentation of the project and insights |

---

## ✔ Status
✅ Task Completed  
This repository contains all required files as per internship guidelines.

---

## 🔗 Dataset Source
Titanic dataset loaded from **Seaborn library** (`sns.load_dataset("titanic")`)

---

