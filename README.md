# Retail Inventory & Sales MIS Analytics 

A retail operations reporting project built in **Google Sheets** using public retail sales and inventory data. The dashboard brings sales performance, product performance, store performance, and inventory health into one management view.

## Project objectives

- Monitor net sales, gross profit, units sold, and reported transaction count.
- Compare sales performance across months, product categories, and stores.
- Identify leading products and categories.
- Review current inventory quantity, value, and stock exceptions.

## Tools used

- Google Sheets
- Pivot tables, `QUERY`, `FILTER`, `VLOOKUP`, `ARRAYFORMULA`, `COUNTIF`, `SUM`, and other spreadsheet formulas
- Charts and dashboard layout

## Dataset

**Source:** Smith, J. (2026). *Retail Transactions and Stocks Data* (Version 1). Mendeley Data. https://doi.org/10.17632/27x8mjm8k4.1

The published dataset is licensed under **CC BY 4.0**.

The project uses two source files:

- `retail_sales_ml_apl.csv` — transaction-level sales records.
- `retail_inventory_ml_apl.csv` — inventory records with validity dates and stock measures.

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

## Dashboard preview
<img width="671" height="702" alt="Dashboard" src="https://github.com/user-attachments/assets/dffff327-39a5-4d35-ae63-142009c37636" />

