# BlueMart Retail Analytics Dashboard

An executive retail dashboard built in **Power BI**. It turns six raw retail files into one view of sales, profit, products, stores, customers and inventory for senior management.

![Executive Overview](screenshots/executive-overview.png)

## Contents

- [Business problem](#business-problem)
- [Dashboard pages](#dashboard-pages)
- [Key findings](#key-findings)
- [Data](#data)
- [Data preparation](#data-preparation)
- [Data model](#data-model)
- [Key measures](#key-measures)
- [Tech stack](#tech-stack)
- [Repository structure](#repository-structure)
- [How to use](#how-to-use)
- [Data notes and limitations](#data-notes-and-limitations)

## Business problem

BlueMart's sales, product, store, customer, inventory and promotion data sit in six separate files. Management cannot see in one place what drives profit, where performance differs, and where discounts and stock need attention.

The dashboard answers nine business questions in plain language, with no code or method shown to the reader:
1. How much did BlueMart sell and earn, and how is it trending?
2. Which categories and channels drive sales and profit?
3. Which cities perform best, and how does it change by month?
4. Which products, brands and subcategories lead?
5. Which stores and store types lead or lag?
6. How do discounts affect profit margin?
7. How much do promotion days lift daily sales?
8. Who are the customers, and who is at risk of leaving?
9. Is stock healthy compared with recent sales?

## Dashboard pages
All pages share the same filters: **Year, City, Store Type, Category and Channel**, plus a **Clear all slicers** button and page navigation buttons.

### 1. Executive Overview
KPI cards: Total Sales, Total Profit, Profit Margin, Units Sold, Transactions, Avg Sale, Active Stores, Products Sold. Charts: sales and profit by month, by category, by channel and by city.
![Executive Overview](screenshots/executive-overview.png)

### 2. Products and Stores
A Sales / Profit / Units switch drives the charts: top 10 products, top 10 subcategories, top 10 stores and sales by store type. KPI cards add Avg Sales per Store, Avg Sales per Product, Top Store and Top Product.
![Products and Stores](screenshots/products-and-stores.png)

### 3. Discounts, Customers and Inventory
Profit margin by discount level, average daily sales on promotion and normal days, customers by loyalty tier, and stock cover by category. KPI cards cover discounts, customers, stock and reorder status.
![Discounts, Customers and Inventory](screenshots/discounts-customers-inventory.png)

## Key findings
Values are for January 2021 to October 2025 with no filters applied.

| Area | Finding |
| --- | --- |
| Overall | Sales 54.88M, profit 15.82M, margin 28.8%, from 482,022 transactions and 1.26M units |
| Category | Electronics is the largest category: 30.51M sales, 56% of the total |
| Channel | Store is the largest channel with 41% of sales; the four other channels bring 59% |
| City | Dubai leads with 56% of sales; Dubai has 28 of the 50 stores |
| Stores | Average sales per store is about 1.10M in every store type |
| Products | The top 10 products bring 22% of sales; the top product is Electronics Batteries 1035 (1.47M) |
| Discounts | 33.96% of sales carry a discount. Margin falls from 33.45% at full price to -2.21% at 35% off |
| Promotions | Promotion days average about 42K in daily sales against about 22K on normal days |
| Customers | 5,000 customers: Silver 58.3%, Gold 30.9%, Platinum 10.8%; 99 are flagged high risk |
| Inventory | No stock line is at or below its reorder point; stock would last about 2,740 days at the recent sales pace |

## Data
The source is the Kaggle dataset [synthetic-retail-dataset-1-2m-transactions](https://www.kaggle.com/datasets/amirkhanh/synthetic-retail-dataset-1-2m-transactions), a synthetic dataset. The raw data files are not stored in this repository; download them from Kaggle.

| File used | One row is | Rows | Fields |
| --- | --- | --- | --- |
| sales.csv | One product line on one transaction | 482,022 | date, store_id, sku_id, customer_id, quantity, unit_price, total_value, channel, discount_pct |
| skus.csv | One product | 200 | sku_id, sku_name, category, subcategory, unit_price, cost_price, brand |
| stores.csv | One store | 50 | store_id, store_name, city, store_type, opening_date |
| customers.csv | One customer | 5,000 | demographics, loyalty_segment, preferred_channel, plus RFM and churn fields |
| inventory.csv | One store and product stock line | 8,735 | stock_on_hand, reorder_point, safety_stock, last_restock_date, snapshot_date |
| promos.csv | One promotion event | 33 | promo_name, start_date, end_date, discount_pct, promo_type |
Sales run from 1 January 2021 to 31 October 2025. Inventory is a single snapshot dated 31 October 2025.

## Data preparation
The Python script `retail.py` (exported from a Colab notebook) prepares the files for Power BI:
1. Loads the six Kaggle files.
2. Cleans sales: converts dates, drops rows with a missing customer, store or product ID, casts IDs to integers, and removes rows with a quantity or total value of zero or less.
3. Builds customer RFM metrics: recency (days since last purchase), frequency (purchase lines), monetary (total spend), average discount and tenure.
4. Labels a customer as churned when recency is over 90 days.
5. Trains a Random Forest classifier (100 trees) to score churn probability, and bands it into Low (up to 0.4), Medium (0.4 to 0.7) and High (above 0.7) risk.
6. Exports the six cleaned files to a `pbi_data` folder for Power BI.

## Data model
Dimension tables filter fact tables in one direction only (single cross-filter direction). Sales and inventory never link directly; they meet through `stores` and `skus`. `DimDate` is a date table created in DAX. `promos` stays unconnected and is used through a calculated column on `DimDate`.
```mermaid
erDiagram
    stores ||--o{ sales : store_id
    skus ||--o{ sales : sku_id
    customers ||--o{ sales : customer_id
    DimDate ||--o{ sales : date
    stores ||--o{ inventory : store_id
    skus ||--o{ inventory : sku_id
    promos {
        int promo_id
        string promo_type
        date start_date
        date end_date
    }
```

## Key measures
```DAX
Total Sales   = SUM(sales[total_value])
Total Cost    = SUMX(sales, sales[quantity] * RELATED(skus[cost_price]))
Total Profit  = [Total Sales] - [Total Cost]
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Discounted Margin =
DIVIDE(CALCULATE([Total Profit], sales[discount_pct] > 0),
       CALCULATE([Total Sales],  sales[discount_pct] > 0))
Avg Daily Sales = AVERAGEX(VALUES(DimDate[Date]), [Total Sales])
Units 90d =
CALCULATE([Units Sold], REMOVEFILTERS(DimDate),
          DATESINPERIOD(DimDate[Date], DATE(2025,10,31), -90, DAY))
Days of Cover = DIVIDE([Units In Stock], DIVIDE([Units 90d], 90))
```
`Day Type` is a calculated column on `DimDate` that marks each date as a promo day or a normal day by checking it against the start and end dates in `promos`.

## Tech stack
- **Python**: pandas, NumPy, scikit-learn (data cleaning, RFM metrics, churn model)
- **Power BI Desktop**: data model, DAX measures, three-page report

## Repository structure
```text
.
├── README.md
├── retail.py                              # data preparation and churn model
├── powerbi/
│   └── retail_dashboard.pbix              # Power BI report
├── docs/
│   └── Retail_Analytics_Dashboard_BRD     # business requirements document
├── screenshots/
│   ├── executive-overview.png
│   ├── products-and-stores.png
│   └── discounts-customers-inventory.png
└── data/                                  # not included; download from Kaggle
```

## How to use
1. Download the dataset from Kaggle and run `retail.py` to create the `pbi_data` folder.
2. Open `powerbi/retail_dashboard.pbix` in Power BI Desktop.
3. If the file paths differ, update the data source (Home, Transform data, Data source settings) to point to your `pbi_data` folder, then refresh.

## Data notes and limitations
- **No currency.** The data does not name a currency, so figures carry no symbol.
- **Synthetic data.** Results describe this dataset and are not real BlueMart results.
- **Sales are net of discount.** `unit_price` in the sales file is already the discounted price.
- **One cost per product.** Profit uses a single `cost_price` per product for all years.
- **Inventory is a snapshot.** It covers 8,735 of 10,000 possible store and product pairs on one day, so it shows position, not trend. Days of Cover uses all sales in the last 90 days.
- **Churn score follows the 90-day rule.** The churn label is based on recency and the model also uses recency as an input, so the score mostly repeats that rule. Treat it as an inactivity alert, not an independent forecast.
- **Customers and inventory ignore Year and Channel filters**, because they are not linked to sales by date or channel.

## Author
Jayesh Ganwani
