

# README.md

# 📊 E-Commerce Fashion Data Analysis — Gayanara Fashion




\

## 📌 Project Overview

This project analyzes the performance of **Gayanara Fashion**, a fictional e-commerce fashion business, using transactional data from **January 2022 to February 2025**.

The analysis goes beyond basic sales reporting by examining the complete customer and operational journey, including:

* Sales and revenue trends
* Order status and realized revenue
* Customer segmentation using RFM
* Customer demographics
* Geographic performance
* Product performance and customer ratings
* Promotion effectiveness
* Payment methods
* Courier performance

The main objective is to transform raw e-commerce transaction data into **actionable business insights** that can support marketing, customer retention, product, and operational decisions.

---
## Struktur GitHub Repository

```text
ecommerce-fashion-data-analysis/
│
├── README.md
│
├── notebooks/
│   └── E_Commerce_Fashion_Data_Analysis_Gayanara_Fashion.ipynb
│
├── data/
   ├── customers.csv
   ├── orders.csv
   ├── order_items.csv
   ├── products.csv
   └── reviews.csv
```

## Fungsi masing-masing folder

| Folder/File  | Fungsi                    |
| ------------ | ------------------------- |
| `README.md`  | Dokumentasi utama project |
| `notebooks/` | Notebook analisis lengkap |
| `data/`      | Dataset CSV               |

---
## 📂 Dataset

The project uses five main datasets:

| Dataset           | Description                                                      |
| ----------------- | ---------------------------------------------------------------- |
| `customers.csv`   | Customer demographic and registration information                |
| `orders.csv`      | Transaction, payment, promotion, shipping, and order status data |
| `order_items.csv` | Products and quantities included in each order                   |
| `products.csv`    | Product, category, brand, price, stock, and rating information   |
| `reviews.csv`     | Customer product reviews and ratings                             |

### Dataset Scale

* **800 customers**
* **3,000 orders**
* **4,986 order items**
* **300 products**
* **1,500 reviews**
* Transaction period: **January 1, 2022 – February 28, 2025**

---

## 🛠️ Tools & Technologies

### Programming & Analysis

* Python
* Pandas
* NumPy

### Data Visualization

* Matplotlib
* Seaborn 

### Development Environment

* Jupyter Notebook

---

# 🔄 Analysis Workflow

```text
Raw E-Commerce Data
        │
        ▼
Data Loading
        │
        ▼
Data Cleaning & Preparation
        │
        ├── Missing Values
        ├── Data Types
        ├── Duplicate Checks
        └── Feature Engineering
        │
        ▼
Business Analysis
        │
        ├── Sales Performance
        ├── Order Status
        ├── Customer RFM
        ├── Demographics
        ├── Geographic Analysis
        ├── Product Performance
        ├── Promotion Analysis
        ├── Payment Methods
        └── Courier Performance
        │
        ▼
Visualization
        │
        ▼
Business Insights & Recommendations
```

---

# 🧹 Data Cleaning

The following preprocessing steps were performed:

* Converted transaction and registration dates into datetime format.
* Created `order_month` and `order_year` features.
* Checked duplicate records across datasets.
* Handled missing `discount_amount_idr` values by replacing them with `0`.
* Replaced missing `promo_code` values with `NO_PROMO`.
* Validated order status categories.
* Joined transaction, customer, product, and order-item information for analysis.

---

# 💰 Realized Revenue

A key analytical decision in this project is distinguishing between **total order value** and **realized revenue**.

The dataset contains several order statuses:

```text
Delivered
Shipped
Processing
Cancelled
Returned
```

For revenue analysis, only orders with:

```python
order_status == "delivered"
```

are considered realized revenue.

This prevents cancelled and returned transactions from being incorrectly treated as completed sales.

---

# 📈 Analysis Performed

## 1. Sales Trend Analysis

Annual and monthly sales performance was analyzed to identify:

* Revenue trends
* Order volume
* Sales growth
* Monthly performance
* Average order value

The analysis shows strong growth during the early period, followed by slower growth in 2024.

> Note: 2025 only contains January–February data, so it should not be directly compared with complete years.

---

## 2. Order Status Analysis

Orders were analyzed by status to identify operational performance and potential revenue leakage.

A significant portion of transactions were either cancelled or returned.

### Key Insight

**Cancelled + returned orders account for almost 16% of total orders.**

This indicates that improving fulfillment, delivery reliability, and customer experience could increase realized revenue without relying entirely on acquiring new customers.

---

## 3. Customer Segmentation — RFM

Customer segmentation was performed using the **RFM framework**:

### Recency

How recently a customer made a purchase.

### Frequency

How frequently a customer completed transactions.

### Monetary

How much money a customer spent.

Each metric was scored using quartiles, producing an overall RFM score.

Customers were then grouped into:

* **High Value**
* **Loyal Customers**
* **Recent / Potential Loyalists**
* **At Risk / Need Attention**

This segmentation can be used to support targeted retention and marketing campaigns.

---

## 4. Customer Demographics

Customer spending and order activity were analyzed by:

* Gender
* Age group

### Key Insight

Female customers contribute approximately **57.72% of spending**, while customers aged **25–34 contribute approximately 42.49%**.

This segment represents an important target for customer acquisition and retention strategies.

---

## 5. Geographic Analysis

Revenue, order volume, delivered rate, and shipping cost were analyzed by province.

### Key Insight

**Jawa Barat** is the largest revenue contributor, generating approximately **Rp169.06 million from 608 orders**.

However, its delivered rate is only **56.74%**, indicating a potential operational issue despite strong revenue contribution.

---

## 6. Product Performance

Products were analyzed based on:

* Units sold
* Revenue
* Category
* Brand
* Price
* Product rating

### Key Insight

Several high-revenue products have ratings below **4.0**.

The top-selling product has a rating of only **3.5**.

This demonstrates that:

> **High sales volume does not necessarily mean high customer satisfaction.**

The company should therefore combine sales data with customer feedback when making product decisions.

---

## 7. Promotion Effectiveness

Promotional campaigns were evaluated using:

* Total orders
* Total sales
* Realized revenue
* Average order value
* Total discount
* Discount ratio
* Delivered rate
* Cancellation rate
* Return rate

The analysis evaluates promotions not only by order volume, but also by **actual realized revenue and operational performance**.

### Key Insight

Promotion effectiveness varies considerably between campaigns.

For example, **MEMBER10** shows stronger operational outcomes, while **FLASHSALE** shows a less favorable combination of delivery performance, cancellation rate, and discount ratio.

---

## 8. Payment Method Analysis

Payment methods were compared based on:

* Order volume
* Order share
* Sales
* Sales contribution
* Average order value
* Delivery performance
* Cancellation rate
* Return rate

This provides insight into customer payment preferences and potential differences in transaction performance.

---

## 9. Courier Performance

Courier performance was analyzed using:

* Total orders
* Order share
* Delivered rate
* Cancellation rate
* Return rate
* Average shipping cost

### Key Insight

**J&T** has the largest order share at approximately **29.87%**, with **896 orders**.

However, it also has the lowest delivered rate at approximately **54.13%**.

**Anteraja** has the highest cancellation rate at approximately **14.33%**.

This suggests that logistics performance is one of the most important operational areas for improvement.

---

# 💡 Key Business Insights

### 1. Business growth is slowing

Sales grew significantly in 2023, but growth slowed in 2024.

This may indicate that the business is moving from an early high-growth stage toward a more mature stage.

### 2. Cancellations and returns create revenue leakage

Almost 16% of orders are cancelled or returned.

Improving order fulfillment could increase realized revenue without requiring equivalent increases in customer acquisition.

### 3. The core customer segment is identifiable

Female customers and the 25–34 age group represent major contributors to spending.

Marketing and retention strategies can therefore be more specifically targeted toward these segments.

### 4. Sales volume and customer satisfaction are not always aligned

Some high-revenue products have relatively low ratings.

Product performance should therefore be evaluated using both **commercial metrics and customer feedback**.

### 5. Promotions should be evaluated using realized revenue

A promotion that generates many orders does not automatically generate strong business value.

Promotion analysis should consider:

```text
Order Volume
+
Realized Revenue
+
Discount Cost
+
Cancellation Rate
+
Return Rate
```

### 6. Logistics is a major operational opportunity

High order volume does not always correspond to strong delivery performance.

Courier and regional delivery performance should be monitored to reduce failed transactions.

---

# 📊 Recommended Business Actions

Based on the analysis, several actions could be considered:

### Marketing

* Focus acquisition and retention campaigns on high-value customer segments.
* Develop targeted campaigns for customers aged 25–34.
* Create personalized offers based on RFM segments.

### Promotion

* Evaluate promotions based on realized revenue rather than order volume alone.
* Review campaigns with high cancellation or return rates.
* Monitor discount ratio to prevent excessive promotional costs.

### Product

* Investigate high-selling products with low ratings.
* Combine sales data with review sentiment and rating information.
* Improve product descriptions, sizing information, and quality control where necessary.

### Operations

* Investigate the low delivery performance of high-volume couriers.
* Analyze regional delivery issues, particularly in high-revenue regions.
* Compare courier performance using delivered, cancelled, and returned rates.

#

---

# 📦 Requirements

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

---

# 🚀 Future Improvements

Potential extensions for this project include:

* Interactive dashboard using Power BI or Tableau
* SQL-based analytical layer
* Customer churn prediction
* Product recommendation system
* Sentiment analysis of customer reviews
* Delivery delay prediction
* Promotion ROI analysis
* Customer lifetime value (CLV)
* Automated business reporting

---

# 👤 Author

**Eko Damar Yogi**

Data Analytics Portfolio Project

Skills demonstrated:

`Python` · `Pandas` · `SQL` · `Data Cleaning` · `EDA` · `RFM Analysis` · `Data Visualization` · `Business Analysis`

---

## ⭐ Project Takeaway

This project demonstrates how raw e-commerce transaction data can be transformed into business insights across the **sales, customer, product, marketing, and logistics dimensions**.

The analysis emphasizes not only *what happened*, but also **why it matters from a business perspective and what actions could be taken next**.
