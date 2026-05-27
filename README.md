# 🍔 McDonald’s Sales Analysis Dashboard

## 📌 Overview
This project is a **McDonald’s Sales Analysis Dashboard** developed using **Power BI** and **Power Query**.  
The dashboard provides insights into customer ordering behavior, sales performance, menu trends, and revenue analysis using transactional order data.

The project combines menu item information with customer order details to create meaningful business insights through data visualization and analysis.

---

# 📂 Dataset Information

## 1️⃣ Menu Items Table (`Sheet1`)

Contains details about McDonald’s menu items.

| Column Name | Description |
|---|---|
| `menu_item_id` | Unique ID for each menu item |
| `item_name` | Name of the menu item |
| `category` | Item category |
| `price` | Price of the item |

---

## 2️⃣ Order Details Table (`order_details`)

Contains transactional order data.

| Column Name | Description |
|---|---|
| `order_details_id` | Unique transaction row ID |
| `order_id` | Customer order ID |
| `order_date` | Date of order |
| `order_time` | Time of order |
| `item_id` | Ordered item ID |

---

# 🔗 Data Model

The data model follows a **One-to-Many Relationship** between the tables.

```text
Sheet1.menu_item_id  →  order_details.item_id
```

This relationship connects menu information with customer orders.

---

# ⚙️ Data Transformation (Power Query)

The following transformations were applied:

- Promoted headers
- Removed blank rows
- Changed column data types
- Merged menu and order datasets
- Expanded item prices into the orders table
- Extracted day names from order dates
- Added custom meal-time categories
- Added weekday/weekend classification

---

# 🧠 Custom Columns

## Meal Time Classification

Orders were categorized based on order time:

| Time Range | Category |
|---|---|
| 5 AM – 12 PM | Morning |
| 12 PM – 5 PM | Afternoon |
| 5 PM – 9 PM | Evening |
| Remaining Hours | Night |

---

## Day Type Classification

| Days | Type |
|---|---|
| Saturday & Sunday | Weekend |
| Monday – Friday | Weekday |

---

# 📊 Dashboard KPIs

The dashboard provides insights into:

- 💰 Total Revenue
- 🛒 Total Orders
- 🍟 Most Ordered Items
- 📦 Sales by Category
- 📅 Weekday vs Weekend Sales
- ⏰ Peak Ordering Hours
- 📈 Average Order Value
- 🍔 Customer Ordering Trends

---

# 🔍 Key Business Insights

## 📌 Sales Performance
- Peak sales occur during afternoon and evening hours.
- Weekend orders contribute significantly to overall sales.

## 📌 Customer Behavior
- Popular menu items drive higher transaction volumes.
- Customers order more frequently during lunch and dinner periods.

## 📌 Product Analysis
- Certain categories contribute more revenue than others.
- High-demand products can be identified for inventory planning.

## 📌 Operational Insights
- Time-based analysis helps optimize staffing and operations.
- Sales trends support better menu and pricing strategies.

---

# 🛠️ Tools & Technologies Used

- Power BI
- Power Query (M Language)
- Excel
- CSV
- Data Modeling
- DAX

---

# 📷 Dashboard Preview

<img width="1128" height="466" alt="image" src="https://github.com/user-attachments/assets/1b153a76-8b1d-4edc-9c90-a7dc3a876e85" />
>

```

---

# 📁 Project Structure

```text
📦 McDonalds-Sales-Analysis
 ┣ 📂 RAW
 ┃ ┣ 📄 mcdonald's menu items.xlsx
 ┃ ┗ 📄 order_details.csv
 ┣ 📄 McDonalds_Sales_Dashboard.pbix
 ┣ 📄 README.md
 ┗ 📄 dashboard-image.png
```

---

# 🚀 Future Enhancements

- Add advanced DAX measures
- Create forecasting analysis
- Build customer segmentation
- Add profit analysis
- Implement drill-through pages

---

# 🎯 Project Objective

The objective of this project is to analyze McDonald’s sales data to identify customer purchasing patterns, evaluate menu performance, analyze revenue trends, and support business decision-making through interactive dashboards.

---

