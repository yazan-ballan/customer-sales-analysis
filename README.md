# Customer Sales Data Cleaning & Analysis

## Project Overview

This project focuses on cleaning and analyzing a messy customer sales dataset. 

The dataset contained missing values and duplicate customer records. The objective was to clean the data properly and extract meaningful business insights.

---

## Dataset Features

- CustomerID
- Age
- Gender
- PurchaseAmount
- City

---

## Data Cleaning Process

The dataset initially contained:

- Missing values in Age, Gender, PurchaseAmount, and City
- Duplicate CustomerID entries

Cleaning steps performed:

- Filled missing Age values using the mean
- Filled missing PurchaseAmount using the median
- Filled missing categorical values (Gender, City) using the mode
- Removed duplicate CustomerID records
- Verified dataset integrity after cleaning

---

## Business Analysis

### 1. Average Purchase Amount
The average purchase amount per customer is approximately **311 monetary units**.

### 2. Gender Spending Behavior
Female customers spend approximately **10% more on average** compared to male customers.

### 3. City Revenue Analysis
Amman generates the highest total revenue among all cities in the dataset.

### 4. Age vs Purchase Behavior
No clear relationship was found between customer age and purchase amount.

---

## Key Skills Demonstrated

- Data Cleaning
- Handling Missing Values
- Duplicate Detection and Removal
- Groupby Analysis
- Business Insight Extraction
- Data Visualization

---

## Tools Used

- Python
- pandas
- matplotlib
- seaborn
- Google Colab

---

## Author

Yazan Ballan  
AI & Data Science Student
