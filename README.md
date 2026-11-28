# Customer Behavior Analysis

An end-to-end data analytics project that takes raw customer shopping data and turns it into business insights using **Python, SQL and Power BI**.

---

## Overview

This project answers questions such as:

- Who are our highest-value customers?
- Which products and categories drive the most revenue?
- How do discounts, subscriptions and purchase frequency affect spending?

The workflow covers the full analytics process: data loading, cleaning, exploratory analysis, SQL querying, dashboarding, reporting and presentation.


## Tools

| Purpose | Tools |
|---|---|
| Data cleaning and EDA | Python (Pandas, NumPy, Matplotlib, Seaborn) |
| Database and queries | PostgreSQL (or MySQL / SQL Server) |
| Dashboard | Power BI |
| Report and presentation | Word/PDF report, Gamma (PPT) |
| Version control | Git and GitHub |

---

## Steps

1. **Load the data** into Python with Pandas.
2. **Explore (EDA):** check structure, summary statistics, distributions and patterns.
3. **Clean the data:** handle missing values, fix data types, remove duplicates and standardise column names.
4. **Load into SQL:** export the clean data to PostgreSQL and run business queries (revenue by category, top customers, discount impact, etc.).
5. **Build the dashboard** in Power BI using the cleaned data.
6. **Write the report and presentation** summarising insights and recommendations.

---

## Dashboard

The Power BI dashboard includes:

- Total revenue, average order value and customer count
- Sales by category, product and location
- Customer segments by age, gender and subscription status
- Impact of discounts and purchase frequency

---


## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/varshaghule/customer_behavior_analysis.git
   cd customer_behavior_analysis
   ```

2. **Install Python libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook
   ```
   Open the analysis notebook and run all cells.

4. **Set up the database**
   - Create a database in PostgreSQL (e.g. `customer_behavior`).
   - Run the SQL scripts in the `sql/` folder.

5. **Open the dashboard**
   - Open the `.pbix` file in Power BI Desktop and refresh the data source.

---

## Project Structure

```
customer_behavior_analysis/
├── data/            # raw and cleaned datasets
├── notebooks/       # Python EDA and cleaning
├── sql/             # SQL queries
├── dashboard/       # Power BI file (.pbix)
├── images/          # dashboard screenshots
├── reports/         # report and presentation
└── README.md
```

---

## Author

**Varsha Ghule**
[GitHub](https://github.com/varshaghule)
