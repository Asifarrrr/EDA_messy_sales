# 📊 EDA & Data Cleaning – Messy Sales Dataset

A beginner-friendly Exploratory Data Analysis (EDA) project using a messy retail sales dataset to understand real-world data quality problems and learn how to investigate, clean, visualize, and preprocess data.

## 📌 Project Overview

In real-world data science projects, datasets are rarely clean. They often contain missing values, inconsistent categories, incorrect data types, duplicates, invalid observations, and extreme values.

This project uses a deliberately messy retail sales dataset containing approximately 600 orders to demonstrate how to identify these problems and handle them step by step.

The notebook is designed as a practical learning session for students who are new to Exploratory Data Analysis.

## 🎯 Objectives

- Understand the structure and characteristics of a dataset.
- Investigate numerical and categorical variables.
- Identify missing values and understand their distribution.
- Detect duplicate records.
- Identify inconsistent categorical values.
- Investigate invalid data types and suspicious observations.
- Visualize data distributions and relationships.
- Detect potential outliers using statistical methods.
- Apply appropriate missing-value imputation techniques.
- Compare data before and after preprocessing.
- Understand feature scaling and correlation analysis.

## 🔍 Project Workflow

### 1. Data Exploration
- Load the dataset using Pandas.
- Inspect its shape, columns, and data types.
- Explore descriptive statistics.
- Analyze numerical and categorical variables.

### 2. Data Quality Investigation
- Identify missing values.
- Detect duplicate records.
- Investigate inconsistent categorical labels.
- Identify incorrect data types.
- Investigate invalid dates and suspicious values.

### 3. Exploratory Data Analysis & Visualization
Explore the dataset using:
- Histograms to understand numerical distributions.
- Boxplots to investigate potential outliers.
- Bar plots to analyze categorical variables.
- Scatterplots to explore relationships.
- Heatmaps to visualize correlations.

### 4. Missing Value Treatment
Explore different imputation techniques:
- Mean imputation.
- Median imputation.
- Mode imputation.

Compare the dataset before and after imputation.

### 5. Outlier Detection
- Understand outliers using boxplots.
- Apply the IQR method.
- Explore Z-score for outlier detection.
- Compare observations before and after treatment.

### 6. Feature Scaling & Correlation
- Understand why scaling is important.
- Explore MinMaxScaler, StandardScaler, and RobustScaler.
- Investigate relationships between numerical variables.
- Interpret positive, negative, strong, and weak correlations.

## 🛠️ Technologies & Libraries

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Scikit-learn** – Imputation and feature scaling.
- **Jupyter Notebook** – Interactive learning environment.

## 📂 Repository Structure

```text
EDA_messy_sales/
│
├── preview/
│
├── EDA Live Session.ipynb
│
├── customers_sales_messy.csv
│
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Open the notebook

```bash
jupyter notebook "EDA Live Session.ipynb"
```

Follow the notebook step by step to explore the dataset, investigate its problems, and practice data preprocessing.

## 📚 Who Is This Project For?

- Students starting their journey in Data Science.
- Beginners learning Pandas and Exploratory Data Analysis.
- Anyone interested in understanding data cleaning and preprocessing.
- Students preparing datasets for Machine Learning.

## 💡 Key Takeaway

**Good data science starts with understanding the data.**

Before building machine learning models, we must investigate the dataset, identify its problems, understand its distributions, and make informed preprocessing decisions.

This project demonstrates that process through practical examples and visualizations.
