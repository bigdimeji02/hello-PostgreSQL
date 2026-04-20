# 🍕 Pizza Sales Analysis (SQL + Power BI)

## 📊 Project Overview
This project is focused on analyzing pizza sales data to understand how the business is performing and where improvements can be made.

The goal was to build a **Minimum Viable Product (MVP) dashboard** that highlights the most important metrics and gives clear insights into daily and weekly performance.

---

## 🎯 Objective
To highlight key metrics that show the overall health of the business and help with better decision-making, especially around sales patterns and product performance.

---

## 🛠️ Tools Used
- SQL (PostgreSQL / pgAdmin) – data cleaning and analysis  
- Power BI – dashboard and visualization  
- CSV dataset from Kaggle  

---

## 📁 Dataset
- Source: Kaggle  
- Format: CSV  
- Size: ~48,000 rows  

---

## 📂 Project Files

All project files can be accessed here:  
https://drive.google.com/drive/folders/1NN2FsmAkaIibz4srnGr1AwC5PwWTvKbb?usp=drive_link

Contents:
- Excel raw version of dataset (CSV)
- Power BI dashboard file (.pbix)
- SQL scripts used for cleaning and analysis
- Full business report (Word.docx)

---

## 🧹 Data Cleaning (SQL)
While importing the data into pgAdmin, all columns were initially loaded as text. From there, I converted them into the correct data types during the cleaning process.

Some of the key steps:
- Fixed date format to proper SQL format (`yyyy-mm-dd`)
- Standardized inconsistent column values
- Corrected naming issues (e.g. one of the pizza names)
- Ran checks across columns to ensure consistency

The dataset was mostly clean, so there were no major issues with missing values or duplicates.

---

### 📁 File Breakdown

- **Dataset (CSV/Excel):** Raw sales data used for the analysis  
- **SQL Scripts:** Contains queries for data cleaning, transformation, and analysis  
- **Power BI File (.pbix):** Interactive dashboard showing key metrics and insights  
- **Report:** Detailed breakdown of findings, insights, and recommendations  
---

## 📈 Analysis (SQL)
Some of the main questions I answered using SQL:

- What are the peak sales hours?
- Which days of the week generate the most revenue?
- Which pizzas and categories perform best?

Example KPI query:

    SELECT COUNT(DISTINCT order_id) 
    FROM pizza_sales_analytics;

I also worked with queries that helped structure data into dimension-style outputs, which made analysis and reporting easier.

---

## 📊 Dashboard (Power BI)
This is an **MVP dashboard**, meaning it focuses only on the most important metrics needed to understand the business quickly.

### KPIs:
- Total Revenue: **817.86k**
- Total Orders: **21.35k**
- Average Order Value: **38.31**

### Visuals Used:
- Bar charts (2)
- Column charts (2)
- Line chart (1)
- Donut chart (1)

### Focus:
The dashboard is designed to give a quick overview of performance and support decision-making without overcomplicating things.

<img width="1366" height="768" alt="Screenshot (120)" src="https://github.com/user-attachments/assets/6af35d48-4e17-425d-9bac-93189b1a394a" />

---

## 💡 Key Insights
- Peak sales occur during **12–1 PM and 6 PM**
- Early mornings (9–10 AM) and late nights (11 PM) are the slowest periods
- Chicken and classic pizzas drive most of the revenue
- Vegetable pizzas generate lower revenue but still have a decent share of orders

That last point stood out because it shows demand is there, but revenue efficiency is lower.

---

## 🧠 Business Recommendations
- Focus staffing during peak hours to avoid delays and lost sales  
- Promote best-selling pizzas more aggressively  
- Use combo deals and add-ons to increase order value  
- Try targeted promotions during slower hours (especially late night)  

---

## ⚠️ Challenges Faced
There weren’t major issues, but I did run into some data consistency problems when moving from SQL to Power BI.

- Had to reload the dataset multiple times after fixing issues in pgAdmin  
- Noticed inconsistencies only after visualization, which required going back and correcting them  
- This helped reinforce the importance of getting the data right before building dashboards

---

## ▶️ How to Use

1. Download files from the Google Drive link above  
2. Open the `.pbix` file in Power BI to explore the dashboard  
3. Review SQL scripts to understand data cleaning and analysis steps  
4. Refer to the report for a full explanation of insights and recommendations
   
---

## 📌 Conclusion
The business is performing well overall, with strong and consistent revenue. Customer behavior is predictable, especially around peak hours.

The MVP dashboard does a good job of showing the key patterns, and it can be expanded further if needed.
