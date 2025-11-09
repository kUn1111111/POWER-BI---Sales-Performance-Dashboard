# Sales Performance Dashboard

## Project Overview
This project presents a comprehensive **Sales Performance Dashboard** built using **SQL Server**, **SSIS**, and **Power BI**. The dashboard is designed to deliver key business insights into sales performance across months, regions, and product categories.

---

## Data Preparation (SQL / SSIS)

### 1. Create Sales Performance View (`vw_SalesPerformance`)
Combine the following tables to create the view:
- **FactResellerSales**
- **DimProduct**
- **DimGeography**
- **DimDate**

#### Columns to Include:
- `ProductCategory`
- `SalesAmount`
- `TotalProductCost`
- `Profit` (calculated as `SalesAmount - TotalProductCost`)
- `OrderDate`

### 2. ETL Process
- Use **SSIS** to load and update data from `vw_SalesPerformance` into the staging table:  
  **dbo.SalesPerformance_Staging**

---

## Power BI Dashboard

### Measures
- **Total Sales** = `SUM(vw_SalesPerformance[SalesAmount])`
- **Total Profit** = `SUM(vw_SalesPerformance[Profit])`
- **Profit %** = `DIVIDE([Total Profit], [Total Sales], 0)`

### KPI Targets
- **Target Profit Margin:** 20%
  - **Green:** > 20%
  - **Orange:** 10–20%
  - **Red:** < 10%

### Visualizations
- **KPI Cards**: Display Total Sales, Total Profit, Profit %
- **Line Chart**: Show performance by month
- **Map Visual**: Display sales by region

---

## Screenshots

> **Replace the image paths below (`/screenshots/...`) with the actual paths of your uploaded screenshots in the repository.**

### KPI Cards Example  
![KPI Cards] (https://bit.ly/POWER-BI_KPIDiscount)

### Monthly Sales Trend  
![Monthly Sales Trend] (https://bit.ly/POWER-BI_ProfitLine_Chart)

### Sales by Region Map  
![Sales by Region Map] (https://bit.ly/POWER-BI_Map)

### Dashboard Overview
![Dashboard Overview] (https://bit.ly/POWER-BI_DashboardOverview)



---

## Usage

1. **Execute the SSIS package** to update the staging table.
2. **Open the Power BI dashboard** and connect it to the staging table.
3. **Explore** KPIs, trends by month, and geographic sales distribution.

---

## Technologies Used

- **SQL Server** (Views, Calculations)
- **SSIS** (ETL Processes)
- **Power BI** (Dashboard, KPI Visuals)

---

## License

This project is for demonstration purposes. Customize as needed for your organization.
