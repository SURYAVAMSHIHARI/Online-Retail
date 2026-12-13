# Online Retail Sales & Customer Analytics

An end-to-end data analytics project examining transactional retail data (December 2010 – December 2011) across 392,692 cleaned transactions, 22K+ orders, and 4,372 active customers. Using Python for data preparation and exploratory analysis alongside a three-page interactive Power BI report, this project uncovers revenue drivers, customer purchasing behavior, and peak sales windows.

---

## 1. Repository Structure

```text
Online-Retail-Analytics/
├── Assets/
│   ├── dashboard.png
│   ├── Analysis.png
│   └── product & Sales.png
├── Codes/
│   ├── PROJECT2.1.ipynb
│   └── project2.2.ipynb
├── Dashboard/
│   └── Online Retail.pbix
├── Data/
│   ├── Online Retail.xlsx
│   ├── online_retail_cleaned_eda.xlsx
│   └── online_retail_cleaned_eda1.xlsx
├── KPI/
│   └── KPIs for Online Retail.docx
└── README.md
```

---

## 2. End-to-End Analytics Workflow

1. **Data Ingestion & Inspection (`PROJECT2.1.ipynb`)**
   * Loaded the raw transactional dataset (`Online Retail.xlsx`, containing 541,909 records across 8 columns) using Pandas and audited missing values, duplicate entries, and data types.
2. **Data Cleaning & Validation (`PROJECT2.1.ipynb`)**
   * Removed records missing a `CustomerID` to ensure accurate customer-level attribution.
   * Dropped exact duplicate rows to prevent double-counting revenue and order volume.
   * Filtered out cancelled invoices (records where `InvoiceNo` starts with `"C"`) as well as non-positive `Quantity` and `UnitPrice` entries, leaving 392,692 valid completed transactions.
3. **Feature Engineering (`PROJECT2.1.ipynb`)**
   * Computed line-item revenue (`TotalPrice = Quantity * UnitPrice`).
   * Extracted temporal dimensions from `InvoiceDate` (`Year`, `Month_Num`, `Month`, `DayName`, `Hour`, and `Date`) and exported the analysis-ready datasets (`online_retail_cleaned_eda.xlsx` and `online_retail_cleaned_eda1.xlsx`).
4. **Exploratory Data Analysis & Outlier Detection (`project2.2.ipynb`)**
   * Visualized monthly revenue seasonality, top-performing countries, highest-grossing products, and shopping patterns by day of the week and hour of the day.
   * Evaluated variable relationships using correlation heatmaps and regression plots (`Quantity` vs. `TotalPrice`).
   * Applied the Interquartile Range (IQR) method to flag high-value wholesale/bulk outliers—retaining them for accurate revenue reporting while using log-scaled and axis-limited views for distribution clarity.
5. **Interactive Dashboarding (`Online Retail.pbix`)**
   * Connected the cleaned dataset to Power BI and built a three-page executive report covering overall sales performance, customer segmentation, and product/time-of-day trends.

---

## 3. KPIs & DAX Measures

The Power BI report tracks core business metrics across three analytical views (`KPIs for Online Retail.docx`):

### Core Performance Metrics
* **Total Revenue:** `8.30M`
* **Total Quantity Sold:** `5M` units
* **Total Orders:** `22K` completed invoices
* **Total Customers:** `4,372` unique buyers

### Core DAX Formulas
```dax
Total Revenue = SUM('online_retail_cleaned_eda'[TotalPrice])

Total Quantity = SUM('online_retail_cleaned_eda'[Quantity])

Total Orders = DISTINCTCOUNT('online_retail_cleaned_eda'[InvoiceNo])

Total Customers = DISTINCTCOUNT('online_retail_cleaned_eda'[CustomerID])

Average Order Value (AOV) = DIVIDE([Total Revenue], [Total Orders], 0)
```

---

## 4. Python Notebooks (`Codes/`)

* **`PROJECT2.1.ipynb` — Data Cleaning & Feature Engineering:** Handles end-to-end preprocessing of `Online Retail.xlsx`, including null filtering, deduplication, cancellation removal, revenue calculation, and datetime feature extraction.
* **`project2.2.ipynb` — Exploratory Data Analysis (EDA):** Contains statistical visualizations built with `matplotlib` and `seaborn` covering monthly trends, geographic distribution, hourly/daily traffic, correlation analysis, linear regression, and IQR outlier detection.

---

## 5. Dashboard Representation

The Power BI workbook (`Dashboard/Online Retail.pbix`) is organized into three pages:

### Page 1: Retail Sales Overview
![Retail Sales Overview](Assets/dashboard.png)
* Summarizes headline KPIs (**8.30M** Total Revenue, **5M** Total Quantity, **22K** Total Orders, and **4,372** Total Customers) alongside high-level sales trends for quick executive tracking.

### Page 2: Customer Analysis
![Customer Analysis](Assets/Analysis.png)
* Breaks down **Customers by Country**, ranks the **Top 10 Customers by Revenue**, tracks **Order Frequency (`Count of InvoiceNo` by `CustomerID`)**, and monitors **Active Customers Over Time**.

### Page 3: Product & Sales Insights
![Product and Sales Insights](Assets/product%20&%20Sales.png)
* Highlights **Top Products by Revenue**, **Top Products by Quantity**, and a **Day vs. Hour Sales Heatmap** to pinpoint peak purchasing windows.

---

## 6. Key Insights & Takeaways

* **Strong Q4 Seasonality:** Revenue builds steadily from September onward and peaks sharply in **November**, driven by pre-holiday retail and wholesale restocking.
* **Heavy Geographic Concentration:** The **United Kingdom** accounts for the vast majority of total revenue and customer volume, followed by key European markets such as the **Netherlands** and **EIRE (Ireland)**.
* **Midday & Midweek Shopping Peaks:** Order volume and revenue concentrate heavily between **10:00 AM and 3:00 PM** (peaking around **12:00 PM**) and perform strongest from **Tuesday through Thursday**.
* **Bulk Buyers Drive High-Value Outliers:** IQR outlier analysis shows that large wholesale transactions significantly skew order totals upward, making repeat B2B/bulk buyers critical to overall revenue performance.
* **Product Revenue Concentration:** A small group of top-performing items—such as *REGENCY CAKESTAND 3 TIER* and *WHITE HANGING HEART T-LIGHT HOLDER*—generates a disproportionate share of total sales, making inventory availability on core SKUs essential.
