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
#### Total revenue,quantity sold and Average order value
  ```sql
  select sum(revenue) as [Total revenue],sum ( quantity) as [Total Quantity],avg (revenue) as AvgOrderValue
  from [Master Sales Table];
  ```
  <img width="1100" height="301" alt="Screenshot 2026-03-24 143836" src="https://github.com/user-attachments/assets/125cbb9e-6024-4b88-9a14-59cb1592a395" />

- Total revenue (25,486,128.86): This is the total gross income generated from all sales recorded in the database.
- Total Quantity (2,999,589): This is the total count of individual units or items sold across all transactions.
- AvgOrderValue (25.486128): This is the average amount of money spent per individual order.

#### Yearly and monthly trends

  ```sql
  select year(order_date) as Year , sum(revenue) as Revenue
  from [Master Sales Table]
  group by  year(order_date)
  order by Revenue desc ;
  ```
```sql
--- 3: Monthly Sales Trend ---
select MONTH(order_date) as [Month Number], Datename(month, order_date) as Month, 
sum(revenue) as Revenue
from [Master Sales Table]
group by MONTH(order_date),Datename(month, order_date)
order by MONTH(order_date);
  ```
  <img width="1111" height="455" alt="Screenshot 2026-03-24 150631" src="https://github.com/user-attachments/assets/60d69f93-9a2b-4f11-8ef0-5ede8ff517a2" />
The yearly figures show a very steady business with almost no deviation between 2023 and 2024, indicating a mature and predictable market. On the monthly side, revenue is fairly balanced but shows clear peaks in January, August, and December. The most notable dip happens in February, which is the only month where revenue falls below the 2 million threshold, while most other months maintain a strong and level performance.


### Product Analysis
#### Top and bottom performing products 
```sql
--- 3: Top Selling Products ---
select top 10 product_id, product_name, sum(quantity) as [Total Sold]
from [Master Sales Table]
group by product_id, product_name
order by [Total Sold] desc;
```
<img width="1366" height="455" alt="Screenshot 2026-03-24 152316" src="https://github.com/user-attachments/assets/69cf4fc1-31ad-487c-99fa-940762055f23" />
This shows  the top ten best selling items, with Truffle Chocolate 80% currently sitting at the number one spot. There is a remarkably small margin of sales between these top products, indicating that the chocolate factory has a very balanced demand across its premium range. Notably, dark chocolate and truffle variations appear most frequently in this list, which highlights them as the core drivers of sales volume compared to other varieties like milk or white chocolate

```sql
--- 4: lowest Selling Products ---
select top 10  product_id, product_name, sum(quantity) as [Total Sold]
from [Master Sales Table]
group by product_id, product_name
order by [Total Sold] asc;
```
<img width="1112" height="341" alt="Screenshot 2026-03-24 162222" src="https://github.com/user-attachments/assets/4a5bb360-e89b-431e-96c7-fefbfb1d2b1a" />
This shows the ten products with the lowest sales volume, where Praline Chocolate 90% is the slowest moving item in the factory's current inventory. While these are the bottom performers, the sales numbers remain relatively high and stable, showing only a small gap between the least popular and most popular items. This suggests that even the lower-ranked products, which feature more Praline and Milk chocolate varieties, still maintain a very consistent level of demand across the board.

### Customer Analysis
#### Top spending customers
  ```sql
  select top 10 customer_id, sum(revenue) as [Total Spent]
  from [Master Sales Table]
  group by customer_id
  order by [Total Spent] desc;
  ```
  <img width="1366" height="395" alt="Screenshot 2026-03-24 153137" src="https://github.com/user-attachments/assets/74a03f6e-4547-45aa-a041-54a83f14cf98" />
This list shows your top ten high-value customers, led by C033309. The spending levels are remarkably close, with less than an 88-unit difference between the first and tenth person, highlighting a very consistent and loyal top-tier customer base.  

 #### Customer growth patterns  
 ```sql
--Customer Growth by Year
select year(order_date) as year , count( distinct customer_id ) [Total customers]
from [Master Sales Table]
group by year(order_date) 
order by [Total customers] desc;
```
<img width="1366" height="118" alt="Screenshot 2026-03-24 153747" src="https://github.com/user-attachments/assets/9606349c-ba3d-4b5e-9393-6fdd3a82b902" />
The customer base shows near perfect stability, with only one additional customer recorded in 2024 compared to 2023. This indicates a flat growth pattern where the factory is successfully retaining its approximately 50,000 customers but is not currently expanding into new markets.

### Store Analysis
#### Revenue by store
  ```sql
  select top 10 store_id,store_name, sum(revenue) [Store Revenue]
  from [Master Sales Table]
  group by store_name, store_id
  order by [Store Revenue] desc;
  ```
<img width="1109" height="257" alt="Screenshot 2026-03-24 154132" src="https://github.com/user-attachments/assets/3949d3e2-1c4f-4ad7-9cd0-cab4a0102ee7" />

Chocolate Store 74 is your highest-grossing location, leading a top-ten list where revenue is distributed remarkably evenly. There is only a small gap of about 3,258 units between the top-performing store and the tenth-ranked store, indicating that your brick-and-mortar success is consistent across different locations rather than being driven by a single standout branch.
 
#### Store performance comparison 
```sql
select top 10 store_id,store_name, sum(revenue) [Store Revenue]
from [Master Sales Table]
group by store_name, store_id
order by [Store Revenue] desc;

--Units Sold per Store
select top 10  store_id,store_name, sum(quantity) [Quantity Sold]
from [Master Sales Table]
group by store_name, store_id
order by [Quantity Sold] desc;

```
<img width="1110" height="590" alt="Screenshot 2026-03-24 154928" src="https://github.com/user-attachments/assets/7c8ff69d-a18f-4c3e-94a4-c7cf823e963f" />

Chocolate Store 74 dominates both rankings, leading in both total revenue and physical units sold. The comparison shows a high correlation between volume and profit, as most of the top-performing stores in terms of quantity (like Store 33 and Store 50) also appear in the top revenue bracket. This indicates a consistent pricing strategy across locations, where higher foot traffic or order volume directly translates into proportional revenue growth.

### Time-Based Analysis
#### monthly sales trends 
```sql
select 
MONTH(order_date) as MonthNumber,
DATENAME(MONTH, order_date) as Month,
sum(revenue) as Revenue
from [Master Sales Table]
group by MONTH(order_date), DATENAME(MONTH, order_date)
order by MonthNumber;
```

<img width="1109" height="413" alt="Screenshot 2026-03-24 160621" src="https://github.com/user-attachments/assets/829a61c1-2ff6-4c7a-b4ae-2f7ba9d327e3" />

#### Sales by day of the week
  ```sql
  --Sales by Day of Week
  select DATENAME(WEEKDAY, order_date) as [Day of week], sum(revenue) as Revenue
  from [Master Sales Table]
  group by DATENAME(WEEKDAY, order_date)
  order by Revenue desc;
  ```
<img width="1104" height="319" alt="Screenshot 2026-03-24 160043" src="https://github.com/user-attachments/assets/b98f9049-0243-4039-953c-0373319dfce0" />
Revenue is incredibly uniform across the week, though Tuesday is the top-performing day for sales. The difference between the strongest day (Tuesday) and the slowest day (Thursday) is very minor, indicating that the business does not rely on a weekend surge and maintains a high, steady volume of customers every single day.

### Discount Analysis
#### Impact of discounts on revenue and sales volume  
```sql
select discount, sum(revenue) as Revenue
from [Master Sales Table]
group by discount
order by Revenue desc;

--Units Sold with Discount
select discount,sum(quantity) as [Quantity Sold]
from [Master Sales Table]
group by discount
order by [Quantity Sold] desc;
```
<img width="1112" height="415" alt="Screenshot 2026-03-24 160949" src="https://github.com/user-attachments/assets/72e89781-4e2d-4a68-9d54-ba00c8847ad3" />
Full-price sales are the overwhelming driver of the business, accounting for the vast majority of both revenue and volume. Interestingly, increasing the discount from 10% to 20% does not significantly boost the number of units sold, which suggests that customers are not particularly price-sensitive. As a result, higher discounts actually lead to a noticeable drop in total revenue without providing a meaningful jump in sales volume.

---

## 🔍 Key Insights

- ProductIDs **P0000** and **P0201** had high transaction volumes despite missing product details  
- Price variations suggest the presence of promotions or dynamic pricing strategies  
- Sales patterns indicate possible seasonality in demand  
- A small number of products contribute a large portion of total revenue (Pareto effect)  

---

## 🚀 Conclusion

This project demonstrates the practical application of SQL in:

- Data cleaning and validation  
- Data transformation and modeling  
- Extracting actionable business insights  

It also highlights common real world data challenges and how to approach them effectively.

---

## 📬 Author

**Matthew Ademola Oluwatosin**  
Aspiring Data Analyst
