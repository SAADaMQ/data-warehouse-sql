# SQL Data Warehouse & Analytics

I built a SQL Server data warehouse to analyze sales by product, customer, and category. It combines **60,398 sales records** with customer and product data from six CRM and ERP files.

## Data Architecture

![CRM and ERP files flow through the Bronze, Silver, and Gold layers in SQL Server](https://github.com/user-attachments/assets/244deb94-2725-40f0-a2d5-29734001a6b8)

The warehouse follows a **Medallion Architecture**. Two stored procedures handle the **ELT** workflow. The first loads raw data into SQL Server, and the second cleans and transforms it in T-SQL.

| Layer | SQL objects | Purpose |
| --- | --- | --- |
| Bronze | Tables | Load the six CSV files with `BULK INSERT` and preserve the source values. |
| Silver | Tables | Clean records, standardize identifiers, and check sales amounts. |
| Gold | Views | Join sales with customer and product data for reporting. |

## Data Flow

Each source file maps to one Bronze table and one Silver table. In Gold, three tables feed the customer dimension, two feed the product dimension, and sales records link to both.

![Mapping of the six CRM and ERP sources to the sales fact and two dimensions](https://github.com/user-attachments/assets/1b0ba2ad-c501-4a36-9978-ee63e71e79df)

## Data Model

The **star schema** centers on `gold.fact_sales`, with one row per order line. An order can include several products, so the customer report counts distinct order numbers.

![Sales star schema with the customer and product dimensions linked to the sales fact](https://github.com/user-attachments/assets/67032331-8813-4c27-9906-95e0e52e5788)

| View | What it contains |
| --- | --- |
| `gold.fact_sales` | Order lines, dates, quantities, unit prices, and sales amounts |
| `gold.dim_customers` | CRM customer profiles enriched with location and demographic data from ERP |
| `gold.dim_products` | Current product details with ERP categories and subcategories |

## Data Quality & Transformation

One line in order `SO58335` shows how the [Silver procedure][silver] handles two common issues.

- **Matching product codes.** The CRM product code `AC-TT-TI-M823` contains two identifiers. I split it into `AC_TT` to match the ERP category and `TI-M823` to match the sales record. This links the sale to the *HL Mountain Tire* in *Accessories*.
- **Checking sales amounts.** The procedure recalculates the line total when it disagrees with the quantity and unit price.

| Order | Product | Quantity | Unit price | Source amount | Expected Silver amount |
| --- | --- | ---: | ---: | ---: | ---: |
| SO58335 | TI-M823 | 2 | 35 | 35 | 70 |

I also used `ROW_NUMBER()` to keep the latest record for each customer ID and `LEAD()` to derive end dates for earlier product versions.

## Analytics & Reporting

The [analysis scripts][analysis] track monthly sales, compare annual product performance, and calculate each category's share of revenue. I also built two [reporting views][reports].

- `gold.report_Customers` groups customers by spending and purchase history, with metrics for average order value and months since the last purchase.
- `gold.report_Products` groups products by revenue and tracks units sold, unique customers, and average selling price.

## Technologies

SQL Server Express · T-SQL · SQL Server Management Studio (SSMS)

## How to Run

<details>
<summary>Set up the database, load the data, and verify an order</summary>

Use a fresh SQL Server database for this project. Both load procedures truncate their target tables before reloading them.

1. Create a database named `DataWareH` in SSMS. Select it for all scripts. In the [schema script][schemas], run `USE DataWareH` separately from the first `CREATE SCHEMA` statement.
2. Create the Bronze tables for [CRM][crm] and [ERP][erp], then create the [Silver tables][ddl].
3. In the [Bronze procedure][bronze], update all six `BULK INSERT` paths to point to the [dataset folder][dataset]. The script uses `datasets`, while the repository uses `dataset`. Make sure SQL Server can read the files.
4. Run the [Bronze][bronze] and [Silver][silver] procedure definitions. Execute the loads below one at a time. Confirm the Bronze load succeeded before starting Silver.

```sql
USE DataWareH;
GO
EXEC bronze.load_bronze;
```

```sql
EXEC silver.load_silver;
```

5. Run the [Gold views][gold] script. To create the [reporting views][reports] for the first time, skip the `DROP VIEW` statements and run each `CREATE VIEW` definition separately from its sample `SELECT` query.
6. Check the order from the data quality example.

```sql
SELECT
    s.OrderNumber,
    p.ProductNumber,
    p.ProductName,
    p.CategoryName,
    s.Quantity,
    s.Price,
    s.SalesAmount
FROM gold.fact_sales AS s
JOIN gold.dim_Products AS p ON s.ProductKey = p.ProductKey
WHERE s.OrderNumber = 'SO58335'
  AND p.ProductNumber = 'TI-M823';
```

The expected result is one line for two tires with a sales amount of 70.

</details>

[dataset]: https://github.com/SAADaMQ/data-warehouse-sql/tree/main/dataset
[schemas]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/__init__database.sql
[crm]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/Data-Warehouse/bronze/create%203%20tables%20for%20crm.sql
[erp]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/Data-Warehouse/bronze/create%203%20tables%20for%20erp.sql
[ddl]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/Data-Warehouse/silver/ddl%20silver.x_namefile.sql
[bronze]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/Data-Warehouse/bronze/bulk%20inserting%20for%20bronze%20stage.sql
[silver]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/Data-Warehouse/silver/load_silver.sql
[gold]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/Data-Warehouse/gold/DDL%20Gold%20Views%20Silver%20to%20Gold.sql
[analysis]: https://github.com/SAADaMQ/data-warehouse-sql/tree/main/scripts/Data-Analysis
[reports]: https://github.com/SAADaMQ/data-warehouse-sql/blob/main/scripts/Data-Analysis/Product%20and%20Customer%20Report%20View.sql
