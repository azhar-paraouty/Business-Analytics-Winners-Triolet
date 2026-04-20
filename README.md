# 📊 BI & Business Analytics Project – Winner’s Triolet

---

## 📌 Overview
This project demonstrates how Business Intelligence (BI) and Business Analytics (BA) can be used to transform raw operational data into actionable insights for decision-making.

The analysis simulates a real-world retail environment (**Winner’s Triolet**) and supports key business functions including:
- Sales performance monitoring  
- Customer segmentation and retention  
- Inventory and supply chain optimization  
- Workforce performance management  

The project aligns with an integrated ERP environment using **Odoo**, ensuring that insights reflect realistic business processes.

---

## 🎯 Project Objectives
The main goal of this project is to:

- Convert raw datasets into structured, analysis-ready data  
- Develop interactive dashboards to monitor KPIs  
- Identify patterns and inefficiencies across business operations  
- Support **data-driven decision-making** at both operational and strategic levels  

---

## 🛠️ Tools & Technologies
- **Microsoft Excel** → Data cleaning, transformation, preprocessing  
- **Tableau** → Dashboard design, visualization, and storytelling  
- **Odoo ERP** → Business process simulation (O2C, P2P, HR integration)  

---

## 📂 Datasets Used
Data was sourced from Kaggle and adapted to fit the business context:

- **Supermarket Sales Dataset (Modified twice)**  
  https://www.kaggle.com/datasets/muhdaniyal/supermarket-sales-cleaned-dataset  

- **Supply Chain Dataset (Used as-is)**  
  https://www.kaggle.com/code/amirmotefaker/supply-chain-analysis/  

- **Employee Dataset (Used as-is)**  
  https://www.kaggle.com/datasets/thedevastator/employee-attrition-and-factors  

> ⚠️ Note: Some datasets were converted from CSV to Excel (.xlsx) for preprocessing and Tableau compatibility.

---

## ⚙️ Data Preparation
Data preparation was a critical step to ensure meaningful analysis.

Key transformations included:
- Filtering data to a single branch, 'Branch A' (**representing Winner’s Triolet**)  
- Creating customer segments (**Wiiv Loyalty vs Walk-In Customers depiction**)  
- Mapping product categories to business-defined structure  
- Removing irrelevant or redundant attributes  
- Defining **profit using gross income** for consistency  

---

## 📊 Dashboards (Tableau)

### 1. Sales & Profit Dashboard
**Purpose:** Monitor revenue trends, product demand, and profitability  

**Key Insights:**
- Bakery & Staples generates the highest profit  
- Beverages has the highest sales volume  
- Some high-volume categories yield lower profit (margin issues)  
- Monthly sales show fluctuations (January peak, February decline)  

**Business Impact:**
- Supports inventory prioritization  
- Identifies pricing and cost optimization opportunities  
- Enables seasonal sales strategy adjustments  

---

### 2. Customer Analytics Dashboard
**Purpose:** Analyze customer segments, revenue contribution, and satisfaction  

**Key Insights:**
- Loyalty customers generate slightly higher revenue and profit  
- Walk-In customers contribute nearly equal revenue (high conversion potential)  
- Female customers dominate loyalty engagement  
- Satisfaction is high, but expectations differ between segments  

**Business Impact:**
- Supports loyalty program expansion  
- Enables targeted marketing strategies  
- Improves customer retention and engagement  

---

### 3. Inventory & Supply Chain Dashboard
**Purpose:** Monitor stock levels, supplier performance, and production efficiency  

**Key Insights:**
- Skincare products face high stockout risk  
- Supplier delays and defect rates impact availability  
- Production inefficiencies increase costs in certain categories  
- Inventory allocation is inconsistent across product types  

**Business Impact:**
- Improves reorder planning and stock management  
- Supports supplier evaluation and diversification  
- Reduces operational costs through efficiency improvements  

---

### 4. Employee Performance Dashboard
**Purpose:** Evaluate workforce productivity, workload, and compensation  

**Key Insights:**
- Salary does not always align with performance  
- High overtime correlates with lower performance (fatigue effect)  
- Workforce is gender-imbalanced  
- Some employees outperform despite average compensation  

**Business Impact:**
- Enables performance-based compensation strategies  
- Improves workload distribution  
- Supports HR planning and diversity initiatives  

---

## 🔄 End-to-End Workflow
This project follows a typical BI pipeline:

1. **Data Collection** → Gather raw datasets  
2. **Data Cleaning (Excel)** → Prepare structured data  
3. **Data Modeling** → Define metrics (sales, profit, KPIs)  
4. **Visualization (Tableau)** → Build interactive dashboards  
5. **Insight Generation** → Identify trends and issues  
6. **Business Decisions** → Translate insights into actions  

---

## 📈 Key Outcomes
- Identified high-performing product categories and revenue drivers  
- Detected inefficiencies in supply chain and production  
- Highlighted customer segmentation opportunities  
- Revealed workforce performance and workload issues  

---

## 📁 Repository Structure
```
/data
   /raw
      ├── dataset1_supermarket_original.csv
      ├── dataset2_supply_chain.xlsx
      ├── dataset3_employees.xlsx

   /processed
      ├── dataset1_supermarket_modified.xlsx
      ├── dataset1_supermarket_modified_final.xlsx

/dashboards
   ├── sales_dashboard.png
   ├── customer_dashboard.png
   ├── inventory_dashboard.png
   ├── employee_dashboard.png
```
---

## 🚀 How to Use This Project
1. Open datasets in Excel to review data preparation steps  
2. View dashboard images in `/dashboards`  
3. (Optional) Recreate dashboards in Tableau using provided datasets  
4. Use insights as a reference for BI reporting and decision-making  

---

## ⚠️ Disclaimer
This project was developed for academic purposes ONLY.  
Datasets are publicly available and may not fully reflect real-world business complexity.

---

## 👤 Author
**Azhar**  
Year 2 Information Systems Student  
Mauritius  

---