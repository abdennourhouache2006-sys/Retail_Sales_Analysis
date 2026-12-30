# Project 01: Retail Sales Analysis

- **Company (fictional):** SuperStore
- **Role:** Junior Data Analyst
- **Tools:** Python, pandas, matplotlib

## Business goal

Understand sales performance and identify the most successful products and categories.

## Dataset

- **Name:** Sample Superstore (Superstore Sales)
- **Source:** [Tableau Public: Sample Data](https://public.tableau.com/app/learn/sample-data)
- **File:** `data/Sample_Superstore.csv`, converted from the `Orders` sheet of Tableau's `.xls` file with no values changed
- **Size:** 10,194 rows, 21 columns (one row per product line in an order)
- **Order dates:** 2023-01-03 to 2026-12-30

This is training data that simulates a retail business. It does not contain records from a real company.

### Columns

| Group | Columns |
|---|---|
| Order | Row ID, Order ID, Order Date, Ship Date, Ship Mode |
| Customer | Customer ID, Customer Name, Segment |
| Location | Country/Region, City, State/Province, Postal Code, Region |
| Product | Product ID, Category, Sub-Category, Product Name |
| Measures | Sales, Quantity, Discount, Profit |

## Key findings

| KPI | Value |
|---|---|
| Total sales | 2,326,154 |
| Total profit | 292,273 |
| Profit margin | 12.56% |
| Orders | 5,111 |
| Average order value | 455.13 |

1. **Sales are growing.** They dipped 4.2% in 2024, then rose 29.8% in 2025 and 21.4% in 2026. November is the strongest month across the four years.
2. **Technology leads on both sales and profit** (839,893 in sales, 17.45% margin). Furniture sells almost as much but keeps only a 2.61% margin.
3. **Best-selling does not mean most profitable.** Three of the top 10 products by sales lose money. The top seller, the Canon imageCLASS 2200 copier, earns about 25,200 in profit.
4. **Three sub-categories lose money:** Tables, Bookcases and Supplies.
5. **High discounts go with losses.** Order lines discounted 30% or more are about 14% of the data and lose 136,009 in total.

| Sub-category | Profit, all order lines | Profit without discounts of 30% or more |
|---|---|---|
| Tables | -17,753 | 13,037 |
| Bookcases | -3,632 | 7,663 |
| Supplies | -1,171 | -1,171 |

Supplies stays negative because its losses come from lines discounted 20%.

![Total profit by sub-category](reports/profit_by_subcategory.png)

![Total profit by discount level](reports/profit_by_discount.png)

![Monthly sales trend](reports/monthly_sales.png)

## Recommendations

1. **Review discounts of 30% or more by sub-category.** Test lower rates before removing them, because some customers may not buy without the discount.
2. **Review prices and costs for Tables and Bookcases**, and look at Supplies separately, since high discounts do not explain its losses.

## Data cleaning

- Removed two rows that repeated an earlier row in every column except `Row ID`, leaving 10,192 rows.
- Restored the missing leading zero in US postal codes.
- Kept orders from both the United States and Canada.

## Project structure

```
Retail_Sales_Analysis/
├── data/
│   └── Sample_Superstore.csv
├── notebooks/
│   └── 01_sales_analysis.ipynb
├── reports/
│   ├── monthly_sales.png
│   ├── profit_by_discount.png
│   └── profit_by_subcategory.png
└── README.md
```

## Run the project

```
pip install pandas matplotlib jupyter
```

Open `notebooks/01_sales_analysis.ipynb` and choose **Run All**.
