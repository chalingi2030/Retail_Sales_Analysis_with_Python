# Kakuma Fresh Mart Sales Analysis

**An end-to-end retail sales analysis in Python (pandas): from a messy raw export to a clear set of business findings.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)


## Executive Summary

Kakuma Fresh Mart sells groceries and household goods through three branches: **Kakuma Town, Lodwar and Kitale**. This project takes three weeks of raw point-of-sale records (**2,509 rows**), cleans them, and analyses **KES 949,214** in revenue to find out where sales come from and what to act on.

**Bottom line:** sales are not weak at any one branch. Revenue is concentrated in a **few products** and in the **weekend**, so staffing and stock should follow those.

| # | Key finding |
|---|---|
| 1 | **Kakuma Town earns about 40% of revenue because it sells more, not because customers spend more.** Its average sale per line is the lowest of the three branches. |
| 2 | **Revenue is concentrated.** Five of 19 products bring in 54% of revenue, and three categories (Grains, Cooking, Dairy) make up about 72%. |
| 3 | **Returning customers do not spend more per sale than new ones** (KES 386 vs 384 on average), and payment habits are alike at every branch. |
| 4 | **Weekend days earn about 41% more than weekdays** (KES 57,141 vs 40,425 per day), and the lift appears at all three branches. |

---

## Business Problem

Management of a multi-branch store needs to know **where revenue really comes from** before deciding how to staff branches, stock shelves and judge performance. The raw sales export could not answer this directly: it contained inconsistent labels, duplicate rows, missing values and impossible quantities.

This project answers four business questions:

1. **Where does revenue come from?** Which branch brings in the most, and is it because customers spend more or because there are more of them?
2. **What drives it?** Which categories and products generate the revenue?
3. **Do customers behave differently?** Do returning customers spend differently from other shoppers, and how do customers pay?
4. **When do we sell most?** Which days are strongest, and is the pattern the same in every branch?

---

## Dataset

| Item | Detail |
|---|---|
| Source file | `kakuma_fresh_mart_sales.csv` (raw) |
| Period | 1 to 21 October 2026 (21 days) |
| Raw size | 2,509 rows, 9 columns |
| Branches | Kakuma Town, Lodwar, Kitale |
| Products | 19 products in 6 categories |
| Columns | `receipt`, `date`, `branch`, `product`, `category`, `qty`, `price`, `payment`, `customer` |

Revenue is calculated as `qty x price`. The analysis dataset contains **2,464 sales lines** after cleaning and excluding extreme quantities.

---

## Methodology

The work follows three stages, each in its own notebook:

```
Explore (raw data)  ->  Clean (fix and flag)  ->  Analyse (answer the questions)
```

### 1. Explore: profile the raw data

Notebook: `Exploring_Data_with_Pandas.ipynb`

Checked shape, data types, missing values, duplicates, summary statistics and unique values for every column. This surfaced the data quality problems below.

### 2. Clean: fix what is certain, flag what is not

Notebook: `Data_Cleaning_with_Pandas.ipynb`

| Issue found | Evidence | Action taken |
|---|---|---|
| Duplicate rows | 30 exact duplicates | Removed (2,509 to 2,479 rows); receipts then confirmed unique |
| Inconsistent branch names | 9 spellings of 3 branches (e.g. `LODWAR`, `kitale`) | Trimmed and standardised to title case |
| Inconsistent categories | 18 spellings of 6 categories | Trimmed and standardised to title case |
| Inconsistent payment labels | `mpesa`, `Mpesa`, `M-PESA`, `M-Pesa` | Mapped to one `M-Pesa` label |
| Missing payment method | 61 blanks | Filled with `Unknown` |
| Dates stored as text | All dates in `dd/mm/yyyy` format | Parsed to datetime (day-first) |
| Missing quantity | 12 records | Dropped, since a sale without a quantity has no revenue |
| Price stored as text | Contained `TBC` entries | Converted to numeric; `TBC` became missing |
| Zero or missing prices | Blanks, `TBC` and `0` values | Filled with the **median price of the same product**; each row marked with an `imputed_price` flag |
| Returns and extreme quantities | Negative quantities; a 999-unit sale of Water | Flagged (`is_return`, `unusual_qty` for qty above 100), not silently deleted |
| Missing customer ID | 1,394 blanks in the raw data | Flagged as `new_customer` (no customer ID recorded) |

The cleaned file was saved as `kakuma_fresh_mart_sales_clean.csv` and reloaded to confirm it.

### 3. Analyse: answer each question with a calculation

Notebook: `Analyzing_Data_with_Python.ipynb`

- Created a `revenue` column and excluded the three flagged extreme quantities (2,467 to 2,464 sales lines).
- **Branch analysis:** `groupby` and `agg` for revenue, sales lines and average sale per line.
- **Product and category analysis:** revenue share by category, top 5 products, and revenue compared with units sold.
- **Customer analysis:** mean and median spend for returning vs new customers, and a `crosstab` of payment methods by branch.
- **Time analysis:** daily revenue, average by weekday, weekend vs weekday, and a pivot table by branch **per day** so that 6 weekend days and 15 weekdays compare fairly.

Every finding was written as a plain-language statement with a "so what" for the business.

---

## Findings

### 1. Branch performance

| Branch | Revenue (KES) | Sales lines | Average per line (KES) |
|---|---:|---:|---:|
| Kakuma Town | 375,795 | 1,000 | 376 |
| Lodwar | 287,493 | 727 | 395 |
| Kitale | 285,926 | 737 | 388 |
| **Total** | **949,214** | | |

Kakuma Town earns about 40% of revenue, **because it sells more, not because customers spend more**. Lodwar and Kitale are not weaker per sale.

### 2. Product and category concentration

| Category | Share of revenue |
|---|---:|
| Grains | 25.2% |
| Cooking | 24.5% |
| Dairy | 22.6% |
| Household | 10.9% |
| Drinks | 10.3% |
| Produce | 6.5% |

| Top 5 products | Revenue (KES) |
|---|---:|
| Eggs | 141,984 |
| Cooking oil | 127,392 |
| Rice | 93,931 |
| Wheat flour | 80,237 |
| Detergent | 73,359 |

Five products bring in **54%** of revenue. **Eggs** is the top earner (about 15% of revenue) yet ranks only **10th by units sold**, while **Water** is the top seller by units. A product should not be judged by volume alone.

### 3. Customer behaviour

| Customer type | Sales lines | Average spend (KES) | Median spend (KES) |
|---|---:|---:|---:|
| Returning | 1,097 | 386 | 250 |
| New | 1,367 | 384 | 260 |

There is no sign that returning customers spend more per line. Cash and M-Pesa each account for roughly **40% to 46%** of sales lines at every branch.

### 4. Timing

| Weekday | Average daily revenue (KES) |
|---|---:|
| Monday | 43,471 |
| Tuesday | 43,789 |
| Wednesday | 39,637 |
| Thursday | 35,974 |
| Friday | 39,253 |
| **Saturday** | **56,029** |
| **Sunday** | **58,252** |

Weekend days earn about **41% more** than weekdays (KES 57,141 vs 40,425 per day). The lift is present in every branch: **38%** at Kakuma Town, **42%** at Kitale and **45%** at Lodwar.

### Business implications

- Schedule more staff and make sure stock is full for **Saturday and Sunday**.
- Keep the **high-revenue products** in stock and well displayed, and do not judge a product by volume alone.
- Read branch differences as **volume differences**, not as weaker customers at Lodwar or Kitale.

### Limitations and open items

- **Short window:** only three weeks of data, so each weekday is seen three times. Differences between individual weekdays are weak evidence, and seasonal products may be missed.
- **To confirm:** the three extreme quantities excluded from the analysis, and the day-first reading of slash-formatted dates.
- **Not covered:** customers and visits, because the file records items only.
- **Imputed prices:** a small number of missing prices were filled with product medians and are marked with the `imputed_price` flag.

---

## Skills Demonstrated

| Skill area | How it is shown in this project |
|---|---|
| **Python and pandas** | Loading, transforming and summarising data with `read_csv`, `groupby`, `agg`, `pivot_table`, `crosstab`, `value_counts` and `transform` |
| **Data profiling (EDA)** | Systematic first look at shape, types, nulls, duplicates, outliers and unique values |
| **Data cleaning** | De-duplication, label standardisation, mapping, type conversion, date parsing, median imputation |
| **Data quality judgement** | Flagging uncertain values (`imputed_price`, `is_return`, `unusual_qty`) instead of silently deleting them |
| **Feature engineering** | Created `revenue`, weekday, weekend indicator and customer-type fields |
| **Business analysis** | Turned raw numbers into KPIs: revenue share, average sale per line, weekend lift, product concentration |
| **Fair comparison** | Normalised weekend vs weekday revenue per day rather than comparing raw totals |
| **Analytical honesty** | Stated sample-size limits, open questions and what the data does not cover |
| **Communication** | Wrote each finding with a "so what", and summarised results for decision makers |
| **Reproducible workflow** | Three clearly ordered Jupyter notebooks, with the cleaned dataset saved and reloaded |

## Author

**Mandela Chalingi Lotilo**
Monitoring, Evaluation and data analysis | Kakuma, Kenya

Email: [chalingimandela@gmail.com](mailto:chalingimandela@gmail.com)
