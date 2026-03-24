# Chocolate-Sales-Data-Analysis-Using-SQL
A data analysis project using SQL to clean, transform, and analyze chocolate sales data. The project involves combining multiple datasets into a master table, handling missing values and inconsistencies, and generating insights on sales performance, customer behavior, product trends, and store performance.
# 🍫 Chocolate Sales Data Analysis

## 📌 Project Overview

This project analyzes a chocolate company's sales data using SQL to uncover key business insights.  
The goal was to clean and transform raw data, combine multiple datasets, and generate meaningful insights to support data-driven decision-making.

## 🛠️ Tools Used

- Microsoft SQL Server  
- Excel (for initial data inspection)

## 📂 Dataset Description

The dataset consists of five related tables:

- **Sales** – transactional data (revenue, quantity, price)  
- **Products** – product details (name, category, cocoa percentage)  
- **Customers** – customer information and loyalty status  
- **Stores** – store location and type  
- **Calendar** – date attributes (week, day, month, year)

All tables were joined to create a **Master Sales Table** for efficient analysis.

# 🔍 Methodology

## 1. Database Setup
- **Database Creation**
  The projects started by creating a database called or named project_analysis.
  
- **Data inportaton and extraction** 
The raw data which was stored in a csv format was imported into the SQL server to create a table and to allow for visualization.

## 🧹 Data Cleaning & Preparation

Several data quality issues were identified during exploration:

- Missing product names for ProductIDs **P0000** and **P0201**  
- Product IDs in sales data not matching the product table  
- Price inconsistencies for the same product  
- Potential duplicate records

### Actions Taken:

- Replaced missing product names with **"Unknown Product"**  
- Validated relationships between tables  
- Checked and handled duplicate records  
- Investigated price variations instead of enforcing uniform pricing  

## 🏗️ Data Modeling

A **Master Sales Table** was created using SQL joins to consolidate all relevant data into a single structure.

This table includes:

- Sales metrics (revenue, quantity, profit)  
- Product details  
- Customer information  
- Store attributes  
- Time-based data
  ```sql
  select s.order_id, s.order_date,ca.week,ca.day_of_week, s.product_id,s.store_id,s.customer_id,s.quantity,s.unit_price,s.discount,s.revenue,s.cost, s.profit,c.age,c.gender,c.loyalty_member,c.join_date,p.product_name,p.brand,p.category,p.cocoa_percent,p.weight_g,st.store_name,st.city,st.country,st.store_type
  into [Master Sales Table] from sales as s
  left join stores as st
  on s.store_id=st.store_id
  left join products as p on s.product_id=p.product_id
  left join customers as c on s.customer_id=c.customer_id
  left join calendar as ca on s.order_date=ca.date
  order by order_id asc;
  ```

This structure improves query performance and simplifies analysis.

---

## 📊 Analysis Performed

### Sales Performance
- Total revenue and quantity sold
  ```sql
  select sum(revenue) as [Total revenue],sum ( quantity) as [Total Quantity],avg (revenue) as AvgOrderValue
  from [Master Sales Table];
  ```
  
- Average order value  
- Yearly and monthly trends  

### Product Analysis
- Top and bottom-performing products  
- Revenue contribution by product  
- Product trends over time  

### Customer Analysis
- Top spending customers  
- Customer growth patterns  

### Store Analysis
- Revenue by store  
- Store performance comparison  

### Time-Based Analysis
- Daily and monthly sales trends  
- Sales by day of the week  

### Discount Analysis
- Impact of discounts on revenue and sales volume  

---

## 🔍 Key Insights

- ProductIDs **P0000** and **P0201** had high transaction volumes despite missing product details  
- Price variations suggest the presence of promotions or dynamic pricing strategies  
- Sales patterns indicate possible seasonality in demand  
- A small number of products contribute a large portion of total revenue (Pareto effect)  

---

## 📁 Project Structure

```
Chocolate-Sales-Analysis/
│
├── sql/
│   ├── data_cleaning.sql
│   ├── analysis_queries.sql
│
├── images/
│   ├── total_revenue.png
│   ├── monthly_sales.png
│   ├── top_products.png
│
├── README.md
```

---

## 🚀 Conclusion

This project demonstrates the practical application of SQL in:

- Data cleaning and validation  
- Data transformation and modeling  
- Extracting actionable business insights  

It also highlights common real-world data challenges and how to approach them effectively.

---

## 📬 Author

**Ademola Tosin**  
Aspiring Data Analyst
