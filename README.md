# 🚗 Used Car Price Prediction – EDA, Data Cleaning & Feature Engineering

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA), data cleaning, and feature
engineering on a Used Car Price Prediction dataset.

The objective is to understand the dataset, identify and resolve data-quality issues,
analyze important patterns, and create meaningful features that can support future
machine learning models for used-car price prediction.

---

## 📊 Dataset Overview

The dataset contains **4,009 used-car records** with information about:

- Brand and model
- Model year
- Mileage
- Fuel type
- Engine
- Transmission
- Exterior and interior colors
- Accident history
- Clean title status
- Vehicle price

The original dataset contains 12 features.

---

## 🔍 Exploratory Data Analysis

The following EDA steps were performed:

- Dataset structure and data-type analysis
- Identification of numerical and categorical features
- Descriptive statistical analysis
- Missing-value analysis
- Duplicate-record detection
- Unique-value and categorical distribution analysis
- Price and mileage distribution analysis
- Outlier detection using boxplots and the IQR method
- Analysis of relationships between vehicle characteristics and price

---

## 🧹 Data Quality Issues Identified

Several data-quality issues were identified during analysis:

### Missing Values

Missing values were found primarily in:

- `fuel_type`
- `accident`
- `clean_title`

### Incorrect Data Types

`milage` and `price` were originally stored as text because they contained formatting
characters such as commas, currency symbols, and mileage units.

### Potential Outliers

Potential extreme values were identified in vehicle price and mileage.

Not all statistical outliers were automatically removed because expensive luxury
vehicles and high-mileage vehicles can represent legitimate observations in the
used-car market.

---

## 🛠️ Data Cleaning

The following cleaning techniques were applied:

- Converted `milage` from formatted text into a numerical feature
- Converted `price` from currency-formatted text into a numerical feature
- Handled missing categorical values using an explicit `Unknown` category
- Checked for duplicate records
- Corrected inconsistent data types
- Investigated potential outliers using the Interquartile Range (IQR) method
- Retained valid extreme observations to avoid unnecessary information loss

---

## ⚙️ Feature Engineering

Several new features were created to improve the dataset for future machine-learning
applications.

### 1. Car Age

Calculated from the model year to represent the age of each vehicle.

### 2. Mileage per Year

Measures the average mileage accumulated per year of vehicle age.

### 3. Accident Status

Encodes whether an accident was reported, no accident was reported, or the status
is unknown.

### 4. Clean Title Status

Converts clean-title information into a machine-readable feature.

### 5. Price per Mile

Represents the relationship between vehicle price and accumulated mileage.

### 6. Age Category

Groups vehicles into age-based categories such as Nearly New, Moderately Used,
Older, and Very Old.

---

## 💡 Key Insights

### 1. Ford is the most represented brand

Ford has the highest number of vehicles in the dataset with 386 records, followed
by BMW and Mercedes-Benz.

### 2. Gasoline is the dominant fuel type

Gasoline-powered vehicles account for the majority of records, with 3,309 vehicles.

### 3. Higher mileage is associated with lower prices

Mileage has a negative correlation of approximately -0.31 with price, suggesting
that higher-mileage vehicles generally tend to have lower prices.

### 4. Newer vehicles tend to command higher prices

Model year has a positive relationship with price, while vehicle age has a negative
relationship with price.

### 5. Used-car pricing depends on multiple factors

Mileage and vehicle age alone do not fully explain price variation. Brand, model,
engine specifications, transmission, accident history, and other characteristics
may also influence vehicle value.

---

## 📁 Repository Structure

```text
used-car-eda/
│
├── used_cars.csv
├── cleaned_used_cars.csv
├── task-3.ipynb
├── .gitignore
└── README.md
```

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

---

## 🚀 Future Scope

The cleaned and feature-engineered dataset can be used to build machine-learning
models for used-car price prediction.

Potential future steps include:

- Categorical feature encoding
- Feature selection
- Train-test splitting
- Model training and evaluation
- Hyperparameter tuning
- Comparison of regression algorithms

---

## 👩‍💻 Author

**Aswathy Santhosh**

Epochs '26 – Assignment 3