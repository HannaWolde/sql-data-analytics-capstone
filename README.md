# SQL Data Analytics Project

This repository demonstrates an end-to-end **Data Warehouse and SQL Analytics** workflow — from data ingestion and storage design to dimensional modeling, querying, and insights generation.

**Author:** Hanna Mersha  
**Project Type:** Capstone / SQL Data Analytics  
**Tools:** SQL Server, SSMS, Excel CSV, Python (optional for ETL)

---

## 📁 Repository Structure
```
sql-data-analytics-project-main/
│
├── datasets/
│   ├── csv-files/                 # Raw CSV data used for analysis
│   └── DataWarehouseAnalytics.bak # SQL Server backup file (database restore)
│
├── docs/
│   ├── Project_Roadmap.png        # High-level roadmap / architecture diagram
│   └── Project_Notes_Sketches.pdf # Notes, sketches, and design documentation
│
├── scripts/                       # SQL scripts (schema, ETL, analytics queries)
│
└── README.md                      # Project overview and usage guide
```

---

## 🎯 Project Overview
The purpose of this project is to design and implement a **Data Warehouse & Analytics System** that transforms raw data into actionable insights using SQL.

**Key Steps**
1. **Data Collection & Ingestion** – Import raw CSV datasets into a relational database.  
2. **Data Cleaning & Transformation** – Apply SQL-based cleaning, type conversion, and normalization.  
3. **Data Modeling** – Build a **star schema** or **snowflake schema** for analytical queries.  
4. **ETL / ELT Automation** – Develop stored procedures or Python scripts for repeatable data loads.  
5. **Data Analysis & Reporting** – Write SQL queries to calculate KPIs, trends, and dimensional summaries.  
6. **Visualization & Insights** – Connect to Power BI / Tableau / Excel for dashboard creation.

---

## 🧱 Database Design (Star Schema Example)

| Table | Description |
|-------|--------------|
| **Fact_Sales** | Transactional facts (OrderID, ProductID, CustomerID, DateKey, Revenue, Quantity) |
| **Dim_Date** | Calendar dimension (DateKey, Year, Month, Quarter, Weekday) |
| **Dim_Product** | Product info (ProductID, Category, Brand, UnitPrice) |
| **Dim_Customer** | Customer info (CustomerID, Segment, Region, Gender) |
| **Dim_Channel** | Sales channel (ChannelID, ChannelName, Platform) |

---

## ⚙️ Setup Instructions

### 1️⃣ Restore Database (SQL Server)
1. Open **SQL Server Management Studio (SSMS)**  
2. Navigate → `Databases → Restore Database…`  
3. Choose the file:  
   ```
   datasets/DataWarehouseAnalytics.bak
   ```
4. Restore under a new name (e.g., `DataWarehouseAnalytics`)

### 2️⃣ Load / Explore Data (from CSV)
```sql
BULK INSERT dbo.Staging_Sales
FROM 'datasets/csv-files/sales.csv'
WITH (
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',
    ROWTERMINATOR = '\n',
    TABLOCK
);
```

### 3️⃣ Run Scripts
Execute SQL scripts from the `/scripts` directory in this order:
1. `01_create_schema.sql`  
2. `02_load_data.sql`  
3. `03_transformations.sql`  
4. `04_analytics_queries.sql`

---

## 📊 Sample Analytical Queries

### Total Monthly Revenue
```sql
SELECT
    YEAR(OrderDate)  AS Year,
    MONTH(OrderDate) AS Month,
    SUM(Revenue)     AS TotalRevenue
FROM Fact_Sales
GROUP BY YEAR(OrderDate), MONTH(OrderDate)
ORDER BY Year, Month;
```

### Top 10 Products by Revenue
```sql
SELECT TOP 10
    p.ProductName,
    SUM(f.Revenue) AS TotalRevenue
FROM Fact_Sales f
JOIN Dim_Product p ON f.ProductID = p.ProductID
GROUP BY p.ProductName
ORDER BY TotalRevenue DESC;
```

### Customer Retention by Quarter
```sql
SELECT
    d.Year,
    d.Quarter,
    COUNT(DISTINCT f.CustomerID) AS ActiveCustomers
FROM Fact_Sales f
JOIN Dim_Date d ON f.DateKey = d.DateKey
GROUP BY d.Year, d.Quarter
ORDER BY d.Year, d.Quarter;
```

---

## 🧪 Validation Checklist
- Verified foreign-key integrity between facts and dimensions  
- Validated aggregations against raw CSV totals  
- Checked null handling and consistent data types  
- Ensured date and currency formats align with reporting standards  

---

## 📈 Future Improvements
- Automate ETL with Python or SSIS  
- Add incremental load logic for large datasets  
- Implement Slowly Changing Dimensions (SCD Type 2)  
- Integrate BI dashboards (Power BI / Tableau)

---

## 📜 License
MIT License © 2025 Hanna Mersha  
Use, modify, and distribute with proper attribution.

---

## 🙌 Acknowledgements
Grateful to instructors and mentors who supported the design and validation of this project.
