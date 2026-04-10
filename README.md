# 📊 Task-02: Data Cleaning and Exploratory Data Analysis (EDA)

## 🧾 Project Overview

This project focuses on performing **data cleaning** and **exploratory data analysis (EDA)** on the Titanic dataset. The goal is to understand the dataset, handle missing values, explore relationships between variables, and identify patterns and trends.

---

## 🔗 Dataset

* GitHub Dataset:
  https://github.com/Prodigy-InfoTech/data-science-datasets/tree/main/Task%202

* Kaggle Dataset:
  https://www.kaggle.com/datasets/yasserh/titanic-dataset

---

## 🎯 Objectives

* Clean and preprocess the dataset
* Handle missing values and duplicates
* Perform exploratory data analysis (EDA)
* Visualize relationships between variables
* Identify patterns and trends affecting survival

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## ⚙️ Steps Performed

### 1️⃣ Data Loading

* Loaded dataset using Pandas
* Checked structure using `.head()`, `.info()`, `.describe()`

---

### 2️⃣ Data Cleaning

* Handled missing values:

  * Filled `Age` with median
  * Filled `Embarked` with mode
  * Dropped `Cabin` column
* Removed duplicate rows
* Fixed data types

---

### 3️⃣ Feature Engineering

* Created new features:

  * `FamilySize` = SibSp + Parch
  * `IsAlone` feature

---

### 4️⃣ Exploratory Data Analysis (EDA)

#### 🔹 Univariate Analysis

* Distribution of Age
* Count of Survived vs Not Survived

#### 🔹 Bivariate Analysis

* Survival vs Gender
* Survival vs Passenger Class
* Age vs Survival

#### 🔹 Correlation Analysis

* Heatmap to identify relationships between numerical features

---

## 📈 Key Insights

* Females had a higher survival rate than males
* First-class passengers were more likely to survive
* Younger passengers had slightly better survival chances
* Passengers traveling alone had lower survival rates

---

## ⚠️ Important Note (Error Fix)

Instead of using:

```python
df['Age'].fillna(df['Age'].median(), inplace=True)
```

Use:

```python
df['Age'] = df['Age'].fillna(df['Age'].median())
df['Embarked'] = df['Embarked'].fillna(df['Embarked'].mode()[0])
```

---

## 📊 Output

* Cleaned dataset
* Visualizations (graphs & charts)
* Insights and conclusions

---

## 📌 Conclusion

Data cleaning and EDA revealed important factors affecting survival in the Titanic dataset, such as gender, passenger class, and family size.

---

## 🚀 Future Work

* Apply machine learning models
* Improve feature engineering
* Perform advanced statistical analysis

---
