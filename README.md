# Vendor Performance Analysis

An end-to-end analysis of a spirits and wine retailer's purchasing, sales, and inventory data. I combined four database tables into one vendor-brand summary table, explored it in Python, tested a pricing question statistically, and built a Power BI dashboard and a written report.

**Tools:** Python (Pandas, NumPy, SciPy, Matplotlib, Seaborn), SQL (SQLite, CTEs and joins), Jupyter Notebook, Power BI

## Business questions
1. Which brands sell little but earn high margins, so pricing or promotion could help?
2. Which vendors bring in the most sales and purchase dollars, and how dependent is the company on a few vendors?
3. Do larger purchases come with a lower unit cost?
4. Which vendors turn inventory slowly, and how much money is tied up in unsold stock?
5. Do top-selling and low-selling vendor-brand groups differ in profit margin, and is the difference statistically significant?

## Data
Four source tables loaded from CSV files into a SQLite database:

| Table | Records |
|---|---|
| purchases | 2,372,474 |
| sales | 12,825,363 |
| purchase_prices | 12,261 |
| vendor_invoice | 5,543 |

The begin and end inventory tables were reviewed and left out, because they describe year-start and year-end stock rather than vendor behavior.
The raw CSV files and the database are not in this repository because of their size. `data/vendor_sales_summary.csv` is the cleaned summary table the analysis uses.

## How it works
1. `scripts/ingestion_db.py` loads each CSV into SQLite, using the file name as the table name, with logging.
2. `scripts/get_vendor_summary.py` joins purchases, prices, sales, and freight with CTEs into one row per vendor and brand (10,692 rows), cleans it (data types, missing values, extra spaces), and adds gross profit, profit margin, stock turnover, and sales-to-purchase ratio.
3. `notebooks/Exploratory_Data_Analysis.ipynb` explores each table and builds the summary query.
4. `notebooks/Vendor_Performance_Analysis.ipynb` runs the analysis below.
5. `dashboard/vendor_performance.pbix` is the Power BI dashboard. `report/Vendor_Performance_Report.pdf` is the written report.

To rerun the pipeline, put the CSV files in a `data/` folder, create a `logs/` folder, and run the two scripts in order.

## Key findings
Analysis rows: 8,565 vendor-brand records left after removing rows with zero or negative gross profit, zero or negative margin, or no sales.

- **Vendor concentration:** the top 10 vendors account for **65.69%** of purchase dollars. The other vendors account for 34.31%.
- **Unsold stock:** about **$2.71M** is tied up in purchased but unsold inventory.
- **Pricing and promotion candidates:** **198** brands sit in the bottom 15% of sales and the top 15% of profit margin.
- **Margins differ by sales group:** the top 25% of records by sales average a **31.17%** margin (95% CI 30.74 to 31.61). The bottom 25% average **41.55%** (95% CI 40.48 to 42.62). A Welch t-test gives t = -17.64, p < 0.001, so the difference is statistically significant.
- **Order size and unit cost:** the average unit purchase price was $39.06 in the smallest third of orders and $10.78 in the largest third.

## Visuals
![Low sales, high margin brands](screenshots/low_sales_high_margin_brands.png)
![Top 10 vendor purchase share](screenshots/top10_vendor_purchase_share.png)
![Profit margin confidence intervals](screenshots/profit_margin_confidence_intervals.png)
![Power BI dashboard](screenshots/dashboard.png)
## Limitations
- The order-size comparison averages unit price across different products, so cheap, fast-selling items and expensive items are mixed. It shows a pattern, not proof that bulk buying alone lowers cost.
- Records with losses or no sales were removed before most analyses, so the findings describe profitable, sold items only.
- The data covers one year, so seasonality cannot be assessed.
- Groups in the margin test are vendor-brand records, not whole vendors.

## Recommendations from the report
Review pricing for low-sales, high-margin brands; reduce reliance on a few vendors; use bulk purchasing where inventory allows; adjust purchase quantities or run clearance sales for slow-moving stock.

## Author
Romina Sharifi | [LinkedIn](https://www.linkedin.com/in/romina-sharifi) | [Portfolio](https://rominasharifi.github.io)
