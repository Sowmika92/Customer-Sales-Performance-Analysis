```markdown
# Customer Sales Analysis

This repo contains a compact script to analyze customer sales:
- Group sales by month and compute monthly totals
- Filter data using AND / OR logic
- Clean and transform text columns
- Extract year, month, day from date columns
- Merge customer info into sales
- Create pivot tables and identify top customers
- Small example pipeline and plotting

Quick start:
1. Install dependencies:
   pip install pandas numpy matplotlib seaborn

   Optional: pip install plotly

2. Run with the provided sample data:
   python customer_sales_analysis.py --sales data/sales_sample.csv --customers data/customers_sample.csv

Files:
- customer_sales_analysis.py — main script with utility functions.
- data/sales_sample.csv — small sample sales file.
- data/customers_sample.csv — small sample customers file.

See the script docstrings for function details and examples.
```
