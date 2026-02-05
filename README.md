# 🍽️ Zomato Restaurant Data Analysis

## 📌 Project Overview
This project performs **exploratory data analysis (EDA)** on the Zomato restaurant dataset to uncover insights about restaurant ratings, cuisines, cities, online delivery, and table booking trends across multiple countries.

The analysis focuses on understanding:
- Popular cuisines
- City-wise rating performance
- Online delivery and table booking availability
- Top-rated restaurants and cities

---

## 📊 Dataset Description
Two datasets are used in this project:

### 1️⃣ Zomato Dataset
- Rows: **9551**
- Columns: **21**
- Key attributes:
  - Restaurant Name
  - Country Code
  - City
  - Cuisines
  - Price range
  - Aggregate rating
  - Rating text
  - Votes
  - Online delivery
  - Table booking

### 2️⃣ Country Code Dataset
- Maps **Country Code → Country Name**
- Used to enrich the main dataset through merging

---

## 🛠️ Tools & Libraries Used
- Python
- Pandas
- Matplotlib
- Seaborn

---

## 🔗 Data Preprocessing
- Loaded CSV files using Pandas
- Merged datasets using **Country Code**
- Handled categorical and numerical columns
- Sorted and grouped data for insights

---

## 🔍 Exploratory Data Analysis (EDA)

### ⭐ Rating Categories
Identified unique rating labels:
- Excellent
- Very Good
- Good
- Average
- Poor
- Not rated

---

### 🍜 Top 20 Most Popular Cuisines
The most common cuisines include:
- North Indian
- North Indian & Chinese
- Chinese
- Fast Food
- Cafe
- Bakery

---

### 🏆 Highest Rated Restaurants
Restaurants were sorted by **Aggregate Rating** to identify top performers globally.

---

### 🌆 City-wise Average Ratings
Calculated average ratings per city to find:
- **Top-rated cities**
- **Lowest-rated cities**

Cities like *Inner City*, *Quezon City*, and *Makati City* showed the highest average ratings, while cities such as *Faridabad* and *Noida* ranked lower.

---

### 🚚 Online Delivery Analysis
- Number of cities offering **online delivery**: **22**
- Identified cities where online delivery is available

---

### 🍽️ Table Booking Analysis
- Number of cities offering **table booking**: **28**
- Analyzed availability across cities

---
