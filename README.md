📊 Samsung Supply Chain Dashboard (Power BI)

A complete end-to-end Supply Chain Analytics Dashboard built in Power BI using CSV datasets.
This project demonstrates real-world data analytics skills including data cleaning, data modeling, DAX measures, and interactive dashboard design.

🚀 Project Objective

To analyze and monitor the end-to-end supply chain operations of Samsung, including:

Supplier performance

Inventory management

Shipment status

Customer deliveries

Delay analysis

KPI monitoring using DAX

🗂️ Step 1 — Data Collection (CSV Files)

The project started with multiple CSV files representing different supply chain entities:

suppliers.csv

inventory.csv

shipments.csv

customers.csv

orders.csv

These files simulate real enterprise supply chain data.

🧹 Step 2 — Data Cleaning in Power BI (Power Query)

Performed data preprocessing using Power Query Editor:

Removed null and duplicate values

Standardized column names

Converted data types (date, numeric, text)

Created new columns for analysis (e.g., delay days, shipment status)

Trimmed and cleaned inconsistent text values

🔗 Step 3 — Data Modeling (Star Schema)

Designed a proper Star Schema Model:

Fact Table: Shipments / Orders

Dimension Tables:

Suppliers

Customers

Inventory

Date

Established relationships using primary and foreign keys to ensure accurate analytics.

🧠 Step 4 — Creating DAX Measures (Business KPIs)

Created multiple DAX measures for KPI tracking:

Total Shipments = COUNT(shipments[shipment_id])

Total Delayed Shipments =
CALCULATE([Total Shipments], shipments[status] = "Delayed")

Delay Percentage =
DIVIDE([Total Delayed Shipments], [Total Shipments]) * 100

Total Inventory = SUM(inventory[stock_quantity])

On-Time Deliveries =
CALCULATE([Total Shipments], shipments[status] = "On-Time")


These measures power the dashboard KPIs and visuals.

📈 Step 5 — Dashboard Design

Built an interactive dashboard with:

KPI Cards (Total Shipments, Delays, Inventory)

Supplier performance charts

Inventory status visuals

Shipment delay analysis

Customer order tracking

Filters and slicers for dynamic analysis

🎯 Key Insights from Dashboard

Identified suppliers causing frequent shipment delays

Monitored inventory shortages

Tracked on-time vs delayed deliveries

Analyzed customer order fulfillment efficiency

🛠️ Tools & Technologies Used

Power BI

Power Query

DAX (Data Analysis Expressions)

CSV Data Sources

Data Modeling (Star Schema)

📷 Dashboard Preview

![Dashboard image](https://github.com/user-attachments/assets/1600cb97-8704-4e8e-93da-37798552fe92)

📌 Conclusion

This project demonstrates practical knowledge of:

Real-world data analytics workflow

Data cleaning and transformation

Data modeling best practices

Writing business DAX measures

Building professional Power BI dashboards

🔗 Author

Arib Khan
Aspiring Data Analyst | AI & ML Enthusiast

⭐ If you like this project, give it a star!
✅ What you do now

Open README.md in VS Code

Replace everything with this content

Save

Run:

git add .
git commit -m "Updated professional README"
git push
