# Sales Dashboard – Power BI

An interactive Power BI report on 50,000 sales orders from 185 countries (January 2010 – 28 July 2017). It shows revenue, profit and orders, each compared with the previous year.

![Profit Analysis](images/profit-analysis.png)

## Pages

| Page | What it answers |
|---|---|
| **Sales** | How much revenue do we make, and which products and regions bring it in? |
| **Profit Analysis** | Where does profit come from, and how does it compare with last year? |
| **Regions** | Which regions and countries order the most? |

![Sales](images/sales.png)
![Regions](images/regions.png)

## Key findings

- Total revenue is **$66.2bn** and total profit is **$19.5bn**, a **29.5%** margin.
- Profit was flat in 2016: **$2.59bn**, down 0.04% on 2015.
- Three of the 12 product types (Cosmetics, Household and Office Supplies) made about **50%** of 2016 profit.
- Sub-Saharan Africa and Europe together made about **51%** of 2016 profit.

2017 is a partial year, so the report compares it with the same dates in 2016.

## How it is built

- **Power Query:** loads the CSV, trims text and sets data types.
- **Data model:** star schema with a `Sales` fact table and `Product`, `Country` and `Date` dimensions.
- **DAX:** totals, averages per order, last-year values, year-over-year change and top 3 / lowest 3 rankings.
- **Report:** three pages with navigation tabs and synced Year, Region and Sales Channel filters.

## How to open it

1. Download `Sales_Dashboard.pbix` and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows).
2. The data is already in the file. To refresh it, download `Sales_date.csv`, then go to **Transform data → Edit parameters** and set `CsvPath` to its location on your computer.

In Power BI Desktop, use **Ctrl + click** on the page tabs.
