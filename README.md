# POS Sales Lakehouse at Scale

A Databricks SQL portfolio project that processes 1 million synthetic POS sale lines, returns, and split tender payments through Delta Lake tables.

## Pipeline

- **Bronze:** generated sales, returns, and tender records.
- **Silver:** standardized sales and returns, plus payment records.
- **Gold:** daily sales by store, sales by product, and tender summaries.
- **Quality checks:** required fields, sale/return signs, amount calculations, and POS record types.
- **Reconciliation:** compares each transaction’s payment total with its sales total.
- **Orchestration:** runs the SQL notebook as a manually triggered Databricks Job.

## Technologies

Databricks SQL, Spark SQL, Delta Lake, Databricks Jobs, GitHub

## Run the project

Open `POS Sales Lakehouse at Scale.ipynb` in Databricks and run its cells in order. The project creates tables in the `workspace.default` schema with the `scale_` prefix.

All records are synthetic and generated for this portfolio project. The tax logic is simplified for demonstration; it does not model complete GST rules.
