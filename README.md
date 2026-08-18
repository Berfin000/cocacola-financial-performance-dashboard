# cocacola-financial-performance-dashboard
Power BI dashboard analyzing Coca-Cola's financial performance using raw Excel data cleaned via Power Query, modeled with star schema relationships, and dynamic DAX measures.

# 🥤 Coca-Cola Company - Financial Performance Dashboard

Power BI dashboard analyzing Coca-Cola's financial performance using raw Excel data cleaned via Power Query, modeled with star schema relationships, and dynamic DAX measures.

---

## 📸 Dashboard Preview
![Dashboard Preview](Screenshot-4.png)

---

## 📌 Project Overview
The objective of this project is to transform unstructured, multi-statement financial data into an interactive and visual dashboard that provides actionable financial insights across Profit & Loss (PnL), Balance Sheet (BS), and Cash Flow (CF) statements.

---

## 🛠️ Data Pipeline & Workflow

### 1. Data Cleaning & Transformation (Power Query)
- **Raw Data Ingestion:** Imported uncleaned Excel files containing multiple financial statements.
- **Data Wrangling:**
  - Removed redundant headers, footers, and unneeded blank rows.
  - Handled missing values and standardized data types across columns.
  - Unpivoted historical year columns into a normalized attribute-value structure.
  - Standardized financial line items for unified reporting.

### 2. Data Modeling & Relationships
- Built a **Star Schema** dimensional model:
  - Created a dedicated **`Dim_Year`** date dimension table to support time-based analysis and filtering.
  - Established 1-to-Many (`1:*`) relationships between the date dimension and the fact tables (`PnL`, `Balance Sheet`, `Cash Flow`).
  - Implemented a dedicated **`_Measures`** table to keep all business calculations organized and maintainable.

### 3. DAX Calculations
Created custom DAX measures to aggregate financial metrics dynamically based on active filters:
- **`Total PnL Amount`:** Dynamic aggregation for Profit & Loss statement items.
- **`Total BS Amount`:** Aggregated totals for Balance Sheet accounts.
- **`Total CF Amount`:** Summed cash inflows and outflows for Cash Flow positioning.

---

## 📊 Key Features & Visualizations
- **Header Slicer:** Multi-year selector for dynamic cross-filtering across all visuals.
- **KPI Cards:** High-level summary of Total PnL, Total BS, and Total CF values.
- **Financial Trend Charts:** Stacked column charts displaying year-over-year changes by line item for PnL and Balance Sheet.
- **Treemap Analysis:** Visual representation of Cash Flow line items based on relative size and impact.
- **Financial Matrix Table:** Detailed multi-period line-item breakdown with horizontal scrolling for granular evaluation.

---

## 🧰 Tech Stack
- **Power BI Desktop** (Data Visualization & Dashboard Design)
- **Power Query / M Language** (ETL & Data Transformation)
- **DAX (Data Analysis Expressions)** (Data Modeling & Custom Aggregations)
- **Microsoft Excel** (Raw Data Source)
