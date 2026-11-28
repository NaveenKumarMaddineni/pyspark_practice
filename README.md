# PySpark practice

My first hands-on notebook for learning **PySpark** (January 2022).
It covers the basics, step by step, on small CSV files.

## What's inside

| Part | What I practised |
|---|---|
| Getting started | Create a SparkSession, read a CSV, look at the schema |
| DataFrames | Select columns, add / drop / rename columns, `describe()` |
| Missing values | Drop rows with nulls (`na.drop`), fill nulls (`na.fill`) |
| Filtering | Filter rows with conditions, combine conditions with `&` and `~` |
| Group by | `groupBy` with `sum` and `count`, `agg` |
| MLlib | Build features with `VectorAssembler` and train a simple `LinearRegression` |

## Files

- `pyspark_practise.ipynb`: the notebook
- `test1.csv`, `test2.csv`, `test3.csv`: tiny sample tables used in the notebook
- `Salary Dataset.csv`: a public salary dataset for extra practice

## Run it

Open the notebook in Jupyter or Google Colab and run the cells from top to bottom.
You need Python and `pyspark` installed.

---

For a bigger and newer set of exercises, see
[sql-pyspark-interview-practice](https://github.com/NaveenKumarMaddineni/sql-pyspark-interview-practice).
