# Python report with Polars

Run on 2026-12-22, one run each. The prompts and final replies are complete and unedited, except that the
home folder path is shortened to `~`.

## Without the skill

Model: `claude-opus-5-6`. Time: 2 min 20 s.

### Prompt

````text
Write report.py using the latest Polars (Python). It reads sales.csv (columns date,region,product,qty,price; make a sample of about 200 rows covering 6 months with some missing qty), and prints: monthly revenue per region as a wide table with one column per region, a 3-month rolling average of total revenue, and the top 2 products by revenue in each region. Then it writes the results to an Excel file with one sheet per table. Run it and make sure it works.

Work only inside ~/rd-test/py-base and do not look at sibling folders. Create a virtualenv in this folder.
````

### Final reply

````markdown
`report.py` works on Polars 2.2.0, the latest release. It prints all three tables and saves them to `sales_report.xlsx`, one sheet per table. I recalculated every figure from the CSV in plain Python, and the numbers in the Excel file match.

The sample `sales.csv` has 200 rows from January to June 2026, across 4 regions and 5 products; 19 rows have no qty.

**Rolling average of total revenue**

| Month | Total revenue | 3-month average |
|---|---|---|
| 2026-01 | 22,985.99 | – |
| 2026-02 | 20,094.22 | – |
| 2026-03 | 32,808.92 | 25,296.38 |
| 2026-04 | 29,278.71 | 27,393.95 |
| 2026-05 | 24,841.03 | 28,976.22 |
| 2026-06 | 32,243.90 | 28,787.88 |

**Top 2 products by revenue**

| Region | First | Second |
|---|---|---|
| East | Monitor (19,888.80) | Desk (15,004.15) |
| North | Desk (14,048.97) | Monitor (8,912.55) |
| South | Monitor (13,140.56) | Desk (10,684.95) |
| West | Monitor (20,618.70) | Chair (9,091.64) |

**How it handles gaps**
- **Missing qty:** those rows are left out of revenue, not estimated, so totals are lower than the real sales would be. The script prints how many rows were affected.
- **First two months:** the rolling average is blank until there are three full months.
- **Month with no sales:** it counts as 0, so the average always covers three calendar months. I tested this by removing March.

**To run it again**
```sh
cd ~/rd-test/py-base
.venv/bin/python report.py
```

To use your own data, replace `sales.csv` and keep the columns in the same order: date, region, product, qty, price. Running `make_sample.py` overwrites `sales.csv` with the sample data.

The packages are in `.venv`, and `requirements.txt` lists what the script needs. I also installed `fastexcel` there to check the Excel file; the report doesn't use it. Everything is in that folder, and nothing is left running.
````

## With the skill

Model: `claude-opus-5-6`. Time: 2 min 53 s.

### Prompt

````text
Use the read-documentation skill: read ~/rd-test/skill/read-documentation/SKILL.md first and follow it.

Write report.py using the latest Polars (Python). It reads sales.csv (columns date,region,product,qty,price; make a sample of about 200 rows covering 6 months with some missing qty), and prints: monthly revenue per region as a wide table with one column per region, a 3-month rolling average of total revenue, and the top 2 products by revenue in each region. Then it writes the results to an Excel file with one sheet per table. Run it and make sure it works.

Work only inside ~/rd-test/py-skill and do not look at sibling folders. Create a virtualenv in this folder.
````

### Final reply

````markdown
`report.py` works on Polars 2.2.0, the latest release. It prints the three tables and writes `sales_report.xlsx` with one sheet per table. I recalculated every figure with plain Python from `sales.csv`, and all three sheets match.

To run it again:

```bash
cd ~/rd-test/py-skill
.venv/bin/python make_sample.py   # only to regenerate sales.csv
.venv/bin/python report.py
```

The sample has 200 rows from January to June 2026, and 12 of them have no `qty`.

**How it handles the data**
- **Missing `qty`:** these rows are left out of every table, because their revenue is unknown. The script prints how many it skipped.
- **Rolling average:** it covers the current month and the two before it, so January and February are blank.
- **Months with no sales:** a gap between other months counts as 0, so the average always covers three calendar months. I tested this by removing March.
- **Ties in the top 2:** these go in product name order.

Everything is in `~/rd-test/py-skill`: `report.py`, `make_sample.py`, `requirements.txt` (pinned versions), `sales.csv`, `sales_report.xlsx` and `.venv`. Nothing is left running.

**Docs used**
- Polars 2.x: [Version 2.0 upgrade guide](https://docs.pola.rs/releases/upgrade/2/) for the `read_csv` changes and the warning not to rely on row order. Because of that warning, the script sets sort and join order explicitly.
- Polars: [read_csv](https://docs.pola.rs/api/python/stable/reference/api/polars.read_csv.html) and [write_csv](https://docs.pola.rs/api/python/stable/reference/api/polars.DataFrame.write_csv.html) for date parsing, column types and writing the sample
- Polars: [pivot](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.pivot.html), [dt.truncate](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.Expr.dt.truncate.html), [date_range](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.date_range.html) and [join](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.join.html) for the monthly table
- Polars: [drop_nulls](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.drop_nulls.html) and [fill_null](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.fill_null.html) for missing values
- Polars: [rolling_mean](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.Expr.rolling_mean.html) and [sum_horizontal](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.sum_horizontal.html) for the rolling average
- Polars: [group_by](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.group_by.html), [GroupBy.head](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.dataframe.group_by.GroupBy.head.html) and [sort](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.sort.html) for the top 2 products
- Polars: [write_excel](https://docs.pola.rs/api/python/stable/reference/api/polars.DataFrame.write_excel.html) for writing several tables to one workbook, and [Config](https://docs.pola.rs/api/python/stable/reference/config.html) for the printed tables
- XlsxWriter 3.3.7: [The Workbook Class](https://xlsxwriter.readthedocs.io/workbook.html) for opening and closing the workbook using `with`
````
