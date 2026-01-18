# SQL EDA – Electronics Sales & Pricing Analysis

## 📌 Project Overview

This project is an **end-to-end Exploratory Data Analysis (EDA) using SQL** on an electronics product dataset. The analysis focuses on **data cleaning, feature engineering, statistical analysis, and business-driven insights** related to pricing, discounts, ratings, reviews, and brand performance.

The project demonstrates strong SQL skills including **data preprocessing, window functions, procedures, statistical measures, and multivariate analysis**, making it suitable for **Data Analyst / Business Analyst roles**.

---

## 🎯 Business Objectives

* Clean and standardize raw e-commerce electronics data
* Engineer meaningful features from unstructured columns
* Analyze **price distribution, discounts, and outliers**
* Study the relationship between **price, ratings, and reviews**
* Compare performance across **brands and sub-categories**
* Derive actionable insights for pricing and product strategy

---

## 📁 Dataset Description

The dataset contains product-level information scraped from an electronics retail platform.

**Base Columns:**

* Sub Category
* Price
* Discount
* Rating (textual)
* Title
* Currency
* Feature (product highlights)

**Example Records:**

* Batteries, Cameras & Camcorders, Desktop Computers & PCs
* Price ranges including single values and ranges (e.g. "$299.99 through $449.99")
* Ratings embedded in text (e.g. "Rated 4.8 out of 5 stars based on 125 reviews")

---

## 🛠 Tools & Technologies

* **MySQL**
* SQL Functions: `REGEXP_SUBSTR`, `SUBSTRING_INDEX`, `CASE`, `PERCENT_RANK()`
* Window Functions & Stored Procedures
* Statistical SQL (Mean, Std, Covariance, Correlation)

---

## 🧹 Data Cleaning & Feature Engineering

Key transformations performed:

### 1️⃣ Price Cleaning

* Removed currency symbols (`$`, `,`)
* Handled price ranges using **average of min–max values**
* Converted price to numeric (`DECIMAL`)

### 2️⃣ Discount Processing

* Created `discount_given` flag (Yes / No)
* Standardized discount types into:

  * No Discount
  * Flat Discount Offers
  * Price Valid Discount
  * Special Discount
* Derived **MRP** using discount logic

### 3️⃣ Rating & Review Extraction

* Extracted numeric **average rating** from text
* Extracted **review count** using regex
* Dropped raw rating column after feature extraction

### 4️⃣ Brand Identification

* Extracted brand names from product titles
* Standardized brand naming (Apple, Nintendo, etc.)

---

## 📊 Exploratory Data Analysis

### 🔢 Numerical Analysis (Price)

* Null value checks
* Min, Max, Mean, Standard Deviation
* Percentile analysis using `PERCENT_RANK()`
* Outlier detection using IQR method
* Histogram-style bucket analysis in SQL

### 🧩 Categorical Analysis

* Sub-category distribution
* Brand-wise product counts

### 📈 Bivariate Analysis

**Numerical vs Numerical**

* Rating vs Review Count (scatter analysis)
* Covariance & Correlation
* Linear regression slope between Price and MRP

**Categorical vs Categorical**

* Brand × Sub-category contingency analysis

**Categorical vs Numerical**

* Brand-wise price consistency
* Mean, Min, Max, Std deviation by brand

### 🔗 Multivariate Analysis

* Sub-category level covariance between ratings and reviews

---

## 🔍 Key Insights

* Prices show **positive skewness** with high-end outliers
* Higher review counts generally lead to **slightly higher ratings** (weak positive correlation)
* Premium brands exhibit **higher but more consistent pricing**
* Discount strategies vary significantly across categories
* Certain sub-categories dominate both volume and revenue potential

---

## 📈 Business Impact

* Helps identify **optimal pricing bands**
* Supports discount strategy optimization
* Enables product positioning by brand and category
* Improves understanding of customer perception via ratings & reviews




