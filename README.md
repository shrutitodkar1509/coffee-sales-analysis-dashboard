# Coffee Sales Analysis Dashboard

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-0A66C2?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data_Visualization-1F4E79?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

An interactive **Microsoft Excel** dashboard built to analyze coffee sales performance from **2019 to 2022**, uncovering revenue trends across coffee varieties, geographic markets, and top-spending customers.

---

## Dashboard Preview

![Coffee Sales Analysis Dashboard](ScreenShots/Screenshot%202026-12-29%20134816.png)

---

## 1. Project Overview

This project analyzes coffee sales data to understand revenue performance, customer purchasing behavior, product performance, and geographical sales distribution.

The objective is to transform raw transactional data into meaningful business insights through an interactive **Microsoft Excel** dashboard that supports data-driven decision-making.

---

## 2. Business Problem

The coffee business requires a centralized view of its sales performance to identify revenue-generating products, high-value customers, and key geographical markets.

Without a structured analysis, management may struggle to identify growth opportunities and make informed business decisions.

---

## 3. Business Objectives

- Evaluate overall sales performance.
- Identify monthly and yearly sales trends from **2019 to 2022**.
- Determine the highest revenue-generating coffee types (**Arabica**, **Excelsa**, **Liberica**, and **Robusta**).
- Analyze sales performance across different countries.
- Identify the **top 5 customers** by revenue.
- Explore purchasing patterns based on **roast type**, **product size**, and **loyalty card membership**.
- Enable dynamic filtering through interactive **Excel Slicers** and a **Timeline**.

---

## 4. Data Preparation and Cleaning

Before performing the analysis, the raw dataset was prepared and transformed into a structured format.

### Data Integration
- Combined the **Orders**, **Customers**, and **Products** tables using common identifiers (`XLOOKUP`) to retrieve customer and product information.

### Data Transformation
- Converted abbreviated coffee types into meaningful names.
- Transformed roast type codes into readable categories.
- Applied appropriate date and currency formatting.
- Created calculated columns for sales analysis.
- Organized the dataset into a structured Excel table.

### Revenue Calculation
```text
Sales Revenue = Quantity × Unit Price  (=L2*E2)
```

![Sales Revenue Formula](ScreenShots/formula.jpeg)

---

## 5. Exploratory Data Analysis (EDA)

Pivot Tables were used to aggregate and analyze the prepared dataset across different business dimensions.

The analysis focused on:
- Sales trends over time.
- Revenue by country.
- Revenue by coffee type.
- Top five customers.
- Sales by loyalty card status.

---

## 6. Key Dashboard Components & Insights

### Interactive Filtering Controls
- **Order Date Timeline:** Filter data dynamically across quarters and years (`2019` – `2022`).
- **Roast Type Slicer:** Segment sales by `Dark`, `Medium`, and `Large`.
- **Size Slicer:** Analyze pack sizes (`0.2 kg`, `0.5 kg`, `1.0 kg`, `2.5 kg`).
- **Loyalty Card Slicer:** Compare purchasing behavior between loyalty card holders (`Yes` / `No`).

### Total Sales Over Time
- Tracks monthly revenue fluctuations from **Jan 2019 to Aug 2022** across **Arabica**, **Excelsa**, **Liberica**, and **Robusta**.
- Highlights seasonal peaks reaching over **$800** in monthly category sales (notably Arabica in late 2021 and Liberica in early 2022).

![Total Sales Over Time](ScreenShots/Screenshot%202026-12-29%20134839.png)

### Country-Wise Sales Distribution
- **United States** leads total sales by a wide margin (over **$35,000**), followed by **Ireland** and the **United Kingdom**.

![Sales By Country](ScreenShots/sales_by_country.png)

### Top 5 Customers
- Ranks the highest-value customers: **Allis Wilmore**, **Brenn Dundredge**, **Terri Farra**, **Nealson Cuttler**, and **Don Flintiff**.

![Top 5 Customers](ScreenShots/Screenshot%202026-12-29%20134903.png)

---

## 7. Key Business Insights

### Overall Sales Performance

| Metric | Value |
| :--- | :--- |
| **Total Revenue** | $45,134.26 |
| **Order Line Items** | 1,000 |
| **Markets Analyzed** | 3 |
| **Coffee Types** | 4 |

### Revenue by Country

| Country | Revenue | Contribution |
| :--- | :---: | :---: |
| United States | $35,638.89 | 78.96% |
| Ireland | $6,696.87 | 14.84% |
| United Kingdom | $2,798.51 | 6.20% |

### Finding & Business Implication
- **Finding:** The United States contributes approximately **79%** of total sales revenue.
- **Business Implication:** The business has a high dependency on a single geographical market, creating potential revenue concentration risk.

---

## 8. Tools & Techniques Used

| Tool / Technique | Purpose |
| :--- | :--- |
| Microsoft Excel | Data analysis and visualization |
| XLOOKUP | Data integration |
| Excel formulas | Revenue calculation and transformation |
| Excel Tables | Structured data organization |
| Pivot Tables | Data aggregation |
| Pivot Charts | Data visualization |
| Slicers | Interactive filtering |
| Timeline | Time-based filtering |

---

## Repository Structure

```text
coffee-sales-analysis-dashboard/
├── Coffee Dashboard.xlsx       # Interactive Excel workbook & dashboard
├── ScreenShots/                # Dashboard & chart visualizations
├── LICENSE                     # MIT License
└── README.md                   # Project documentation
```

---

## How to Use

1. Download or clone this repository:
   ```bash
   git clone https://github.com/shrutitodkar1509/coffee-sales-analysis-dashboard.git
   ```
2. Open [`Coffee Dashboard.xlsx`](Coffee%20Dashboard.xlsx) in **Microsoft Excel**.
3. Use the **Order Date**, **Roast Type**, **Size**, and **Loyalty Card** slicers to explore the data interactively.

---

## Author

**Shruti Todkar** — [@shrutitodkar1509](https://github.com/shrutitodkar1509)

*Built as part of a Data Analytics portfolio project.*
