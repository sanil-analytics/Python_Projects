# Python Projects

Data processing and analysis notebooks written with pandas. They clean sales data, split it by region, combine it into a single report, and summarise performance against target.

## Notebooks

| File | What it does |
|---|---|
| `Regional Sales Data Consolidation.ipynb` | Reads a sales CSV, splits the records into East, West, North, and South, saves each region to its own sheet in one Excel file, then combines the sheets into a single Master_Data sheet. |
| `Sales_Summary.ipynb` | Reads the sales and target files, cleans dates and region names, groups by region, year, and month, and calculates variance, achievement, profit margin, and average sales per order. Formats the result as a summary table. |

## Techniques used

- Reading CSV and Excel files with `pd.read_csv` and `pd.read_excel`
- Date parsing with mixed formats (`to_datetime` with `dayfirst` and `errors="coerce"`)
- Cleaning text with `.str.strip()` and `.str.title()`
- `groupby`, `agg`, and `merge` to combine sales and target data
- Writing several sheets to one workbook with `pd.ExcelWriter`
- Formatting numbers, including Indian-style digit grouping

## Data needed

Both notebooks expect data files in the same folder as the notebook:

- `sales_data.csv`: transaction records, with columns such as `Order_ID`, `Order_Date`, `Region`, `Sales_Amount`, and `Profit`
- `sales_targets.csv`: monthly targets by region, used by `Sales_Summary.ipynb`

The consolidation notebook creates `region_data.xlsx` and `consolidated_region_data.xlsx` when it runs, so you don't need to supply them.

## How to run

1. Put the data files in the same folder as the notebook.
2. Open the notebook in Jupyter Notebook or JupyterLab.
3. Run the cells from the top, in order, using **Run → Run All Cells**.

## Data

Sample data created for this portfolio. No real customer or company data is included.
