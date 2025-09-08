#  Global Superstore Sales Analysis (Power BI)

##  Project Overview

This project presents a comprehensive sales analysis of the Global Superstore dataset using **Microsoft Power BI**. The primary objective was to uncover key business insights, identify performance metrics, and develop an **interactive dashboard** to monitor **sales, profits**, and **customer behavior** across regions and product categories.

---

## Phase 1: Data Preparation and Transformation

### Data Loading
- Imported the **Orders** sheet from the Global Superstore Excel file into **Power BI Desktop**.

###  Data Cleaning
- Removed null values from the **Sales**, **Profit**, and **Quantity** columns to ensure data quality.

###  Data Typing
- Standardized data types for analysis:
  - `Order Date` → Date
  - `Sales`, `Profit` → Decimal Number
  - `Quantity` → Whole Number

### Custom Column
- Created a new column:  
  `Profit Margin = [Profit] / [Sales]`  
  to analyze profitability at a granular level.

---

## 📐 Phase 2: Dashboard Design

### Structure
- Designed a **multi-page interactive dashboard**:
  - **Executive Summary**
  - **Product & Regional Analysis**

### Key Visualizations
- **Line and Clustered Column Chart**:  
  Visualizes **total sales** and **profit** by product category.

- **Matrix Table**:  
  Displays **sales**, **profit**, and **average profit margin** by **region** and **country**.

- **Scatter Plot**:  
  Illustrates the relationship between **sales** and **profit** by **sub-category**.

### 🔍 Interactivity
- Added slicers for:
  - **Year**
  - **Region**
  - **Category**
  - **Segment**  
  to enable dynamic filtering and deep-dive analysis.

---

## Tools & Technologies

- **Microsoft Power BI**
- **Power Query**
- **DAX (Data Analysis Expressions)**

---

## 📈 Data Analysis & Insights

- **Profitability Trends**:  
  Identified high- and low-performing product sub-categories through profit margin analysis.

- **Regional Performance**:  
  Highlighted strengths and weaknesses in sales and profit by **region** and **country**.

- **Customer Segmentation**:  
  Explored performance across customer segments:  
  `Consumer`, `Corporate`, and `Home Office`.

---

## How to Use

1. **Download** the `.pbix` file:  
   `Global_Sales.pbix` from this repository.

2. **Open** it with **Power BI Desktop**.

3. **Explore** the interactive dashboard and use the slicers to analyze the data from different perspectives.

---


## 📁 Dataset Source
The dataset used in this project is publicly available and commonly used for educational purposes:  
**Global Superstore**

---

## 🏁 License
This project is open-source and available under the [MIT License](LICENSE).

