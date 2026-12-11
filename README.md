# Olist E-Commerce Data Analysis | Power BI

An interactive Power BI project exploring the Brazilian E-Commerce Public Dataset by Olist. The report analyzes sales performance, customer activity, product performance, and other business metrics through interactive dashboards.

## Project Overview

This project uses real-world e-commerce data to understand business performance and identify useful insights through data analysis and visualization.

### Analysis Period

**January 2017 – August 2018**

The report focuses on this period to maintain consistency by excluding incomplete periods at the beginning and end of the dataset.

## Dashboard Preview

### Home Page
![Home Page](screenshots/01_Home.png)

### Overview Dashboard
![Overview Dashboard](screenshots/02_Overview.png)

### Sales Analysis Dashboard
![Sales Analysis Dashboard](screenshots/03_SalesAnalysis.png)

## Data Preparation & Modelling

Data preparation and modelling were performed using Power BI and Power Query.

Key steps include:

- Imported the nine CSV files provided in the Olist dataset.
- Cleaned payment method labels for consistent presentation.
- Created a dedicated Date Table for time-based analysis.
- Created a Geography Lookup table by grouping duplicate ZIP code prefixes and calculating average latitude and longitude.
- Established relationships between the tables using a single-direction filtering approach.
- Applied a consistent analysis-period filter across analytical report pages.

## DAX & Measures

Created DAX measures to calculate key business metrics, including:

- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Delivery Rate
- Average Review Score
- Products Sold
- Freight Cost
- Delivery Performance

Additional measures support interactive trend analysis and category-based filtering.

## Interactive Power BI Features

The report incorporates:

- Multi-page dashboard navigation
- Interactive slicers and filters
- Dynamic revenue and order trends
- Drill-down time analysis
- Cross-filtering between visuals
- DAX-based calculations
- Geographic visualizations

## Report Pages

| Page | Status |
|---|---|
| Home | Completed |
| Overview | Completed |
| Sales Analysis | Completed |
| Product Analysis | Planned |
| Customer Analysis | Planned |
| Geographical Analysis | Planned |
| Delivery Analysis | Planned |
| Payment Analysis | Planned |

## Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- Brazilian E-Commerce Public Dataset by Olist

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce?resource=download)

The dataset contains approximately 100,000 anonymized e-commerce orders from 2016 to 2018 and includes nine CSV files covering orders, customers, products, sellers, payments, reviews, and other related information.

**Dataset License:** CC BY-NC-SA 4.0

The dataset is provided by Olist. The original CSV files are not included in this repository. Please download them directly from the Kaggle source.

## Repository Structure

```text
Olist-Ecommerce-Analysis/
├── screenshots/
│   ├── 01_Home.png
│   ├── 02_Overview.png
│   └── 03_SalesAnalysis.png
├── olist_ecommerce_analysis.pbix
└── README.md
```

## How to View the Project

1. Download the `.pbix` file from this repository.
2. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
3. Open the downloaded file in Power BI Desktop.

## Project Status

**In Progress**

This project is being developed incrementally, with additional analytical pages and features planned.