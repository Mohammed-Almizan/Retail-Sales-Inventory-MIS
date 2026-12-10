# Retail Sales & Inventory MIS Dashboard

A retail operations reporting project built in **Google Sheets** using public retail sales and inventory data. The dashboard brings sales performance, product performance, store performance, and inventory health into one management view.

> **Data note:** This is an independent retail case study. The data is not from DMart and should not be presented as DMart's internal data. The dashboard uses a ₹ symbol as a display convention for easy reading; the source dataset does not specify the currency.

## Project objectives

- Monitor net sales, gross profit, units sold, and reported transaction count.
- Compare sales performance across months, product categories, and stores.
- Identify leading products and categories.
- Review current inventory quantity, value, and stock exceptions.
- Screen product-store combinations for possible replenishment review.

## Tools used

- Google Sheets
- Pivot tables, `QUERY`, `FILTER`, `VLOOKUP`, `ARRAYFORMULA`, `COUNTIF`, `SUM`, and other spreadsheet formulas
- Charts and dashboard layout

## Dataset

**Source:** Smith, J. (2026). *Retail Transactions and Stocks Data* (Version 1). Mendeley Data. https://doi.org/10.17632/27x8mjm8k4.1

The published dataset is licensed under **CC BY 4.0**. Please retain attribution when reusing the data.

The project uses two source files:

- `retail_sales_ml_apl.csv` — transaction-level sales records.
- `retail_inventory_ml_apl.csv` — inventory records with validity dates and stock measures.

The source files are not duplicated in this repository because they are large. Download them from the Mendeley Data page above to reproduce the analysis. The completed workbook contains the working sheets and dashboard.

### Data coverage

- Sales period: 1 June 2025 to 24 April 2026.
- Inventory records: historical records plus open-ended records.
- Stores: 40.
- Sales product identifiers: 2,326 unique SKUs.
- Product divisions: Scholar Footwear, Femme Footwear, and Junior Apparel.

## Key results

| Measure | Result |
|---|---:|
| Net sales | 10,482,110.25 |
| Gross profit | 4,634,359.15 |
| Gross margin | 44.21% |
| Net units sold | 116,995 |
| Reported transactions (sum of source field) | 131,120 |
| Open-ended inventory records | 22,701 |
| Current inventory stock selling value | 3,592,535.99 |
| Current inventory stock cost value | 1,804,169.10 |
| In-stock inventory records | 19,596 |
| Zero-stock inventory records | 2,784 |
| Negative-stock inventory records | 321 |
| Stores | 40 |

**Currency qualification:** Amounts are shown without a currency designation in this README because the published dataset does not identify a currency. The workbook's ₹ display is a presentation convention only, not confirmation that the original amounts are INR.

## Method summary

1. Preserved the original sales and inventory data as source sheets.
2. Created a sales working sheet and calculated gross profit as sales amount minus COGS.
3. Kept negative sales and return records so net sales and profit would not be overstated.
4. Identified open-ended inventory records using the source's `9999-12-31` end-date marker. These records were used as the latest active inventory snapshot; historical records were retained in the source sheet.
5. Aggregated inventory by product and sales by product, category, and store.
6. Matched product-store sales to current inventory using product number and store identifiers.
7. Built KPI summaries, charts, and stock-exception views.

## Dashboard preview

![Retail Sales and Inventory MIS dashboard](images/dashboard-preview.png)

## Workbook and report

- `Retail_Inventory_Sales_MIS.xlsx` — working workbook with source data, analysis sheets, and dashboard calculations.
- `reports/Retail_Sales_Inventory_MIS_Project_Report_Interview_Guide.docx` — plain-English project report and interview preparation guide.
- `reports/Retail_Sales_Inventory_MIS_Project_Report_Interview_Guide.pdf` — PDF reading copy.

## Business interpretation

- December 2025 is the highest-sales month in the covered period.
- April 2026 is a partial month because the data ends on 24 April; it should not be compared with full months without qualification.
- The latest inventory snapshot includes zero and negative stock records that should be investigated.
- Product-store combinations with net units sold in the latest 30-day sales period greater than recorded current stock are flagged for **replenishment review**, not treated as confirmed purchase orders.

## Limitations

- The source does not specify currency.
- The reported transaction count is the sum of the source's `Number of Transactions` field; it is not a distinct receipt count derived from a transaction ID.
- `9999-12-31` is treated as the open-ended end-date marker for the active inventory snapshot.
- A product-store match may be unavailable between recent sales and the inventory snapshot. Unmatched combinations are retained as exceptions rather than silently removed.
- The replenishment flag is a simple screening rule. It does not account for supplier lead time, safety stock, order multiples, or a formal reorder point.
- The workbook is a portfolio exercise using public sample data, not a live production MIS system.

## Suggested repository contents

```text
Retail-Sales-Inventory-MIS/
├── README.md
├── Retail_Inventory_Sales_MIS.xlsx
├── images/
│   └── dashboard-preview.png
└── reports/
    ├── Retail_Sales_Inventory_MIS_Project_Report_Interview_Guide.docx
    └── Retail_Sales_Inventory_MIS_Project_Report_Interview_Guide.pdf
```
