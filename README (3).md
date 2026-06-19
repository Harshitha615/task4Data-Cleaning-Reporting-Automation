# 📊 Data Cleaning & Reporting Automation Pipeline

An end-to-end Python pipeline that automates data cleaning, preprocessing, and Excel report generation — turning messy, real-world sales data into a polished, interactive report ready for analysis.

---

## 🚀 Features

- **Automated data generation** — simulates realistic dirty datasets with missing values, duplicates, inconsistent casing, and mixed date formats
- **Full cleaning pipeline** — handles duplicates, missing values, text normalization, date parsing, email validation, and outlier capping
- **Automated Excel report** — generates a multi-sheet workbook with KPI dashboards, pivot tables, bar charts, pie charts, and a line trend chart
- **Audit trail** — every cleaning step is logged and included as a dedicated sheet in the report

---

## 📁 Project Structure

```
data-cleaning-pipeline/
│
├── scripts/
│   ├── 01_generate_messy_data.py   # Generate raw messy dataset
│   ├── 02_clean_data.py            # Data cleaning pipeline
│   └── 03_generate_report.py       # Automated Excel report builder
│
├── raw_sales_data.xlsx             # Raw input (generated)
├── clean_sales_data.xlsx           # Cleaned output
├── Sales_Report.xlsx               # Final automated report
│
├── README.md
└── LICENSE
```

---

## 🛠️ Requirements

- Python 3.8+
- pandas
- openpyxl
- faker

Install all dependencies:

```bash
pip install pandas openpyxl faker
```

---

## ▶️ Usage

Run the scripts in order:

```bash
# Step 1 — Generate a messy raw dataset (215 rows)
python scripts/01_generate_messy_data.py

# Step 2 — Clean the data
python scripts/02_clean_data.py

# Step 3 — Generate the automated Excel report
python scripts/03_generate_report.py
```

The final report `Sales_Report.xlsx` will be created in the project root.

---

## 🧹 Cleaning Steps

| Step | Issue Handled | Method |
|------|--------------|--------|
| 1 | Duplicate rows | `drop_duplicates()` |
| 2 | Inconsistent text casing | `str.strip().str.title()` |
| 3 | Mixed date formats | Multi-format `strptime` parsing |
| 4 | Missing numeric values | Median imputation |
| 5 | Missing categorical values | Mode / constant fill |
| 6 | Invalid emails | Regex validation flag |
| 7 | Revenue outliers | IQR capping (1.5×) |
| 8 | Derived columns | `TotalSale`, `SaleYear`, `SaleMonth` |

---

## 📈 Report Sheets

| Sheet | Contents |
|-------|----------|
| Executive Summary | 5 KPI cards, revenue by region table + bar chart, revenue by category table + pie chart |
| Monthly Trend | Month-by-month revenue & orders with line chart |
| Cleaned Data | Full cleaned dataset (192 rows) |
| Cleaning Log | Step-by-step audit trail of all transformations |

---

## 📊 Sample Results

- **Raw data:** 215 rows, 131 missing values, 15 duplicates
- **Clean data:** 192 rows, 0 missing values in key fields
- **Date formats handled:** `YYYY-MM-DD`, `DD/MM/YYYY`, `MM-DD-YYYY`, `DD Mon YYYY`

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 🙌 Acknowledgements

Built with [pandas](https://pandas.pydata.org/), [openpyxl](https://openpyxl.readthedocs.io/), and [Faker](https://faker.readthedocs.io/).
