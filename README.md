# Sales and Customer Analytics Pipeline

## 1. Project overview

This project takes two JSON datasets, cleans and loads them, and brings the results together in Power BI. The sales pipeline runs in Python and SQLite. The customer pipeline runs in SQL Server Integration Services (SSIS). Power BI uses a shared Region dimension to show sales and customer loyalty side by side.

| Task | Input | Main files | Output |
| --- | --- | --- | --- |
| 1. Sales ETL | `sales_data.json` and `sales_incremental.json` | `sales_etl.ipynb` and `schema.sql` | A SQLite sales database, run history, and `etl.log` |
| 2. Database design and SQL analysis | Three CSV files exported from the cleaned sales data | `schema.sql`, `indexes.sql`, `queries.sql`, and `run_demo.py` | A normalized SQLite database, five query results, and query plans |
| 3. Customer ETL | `customer_data.json` | `CustomerJson.dtsx`, `sql/setup.sql`, and `sql/results.sql` | Published customers and logged rejections in `CustomerEtlDemo` |
| 4. Power BI | Validated sales, products, and customer data | `SalesAndCustomers.pbip`, its semantic model, and `measures.dax` | A dashboard, a preview, and reference figures |

Task 2 starts with an export from the final Task 1 database. The Power BI demo uses an embedded snapshot, so rerunning SSIS locally does not refresh the report. The sales and loyalty datasets have separate sets of customer IDs. The dashboard connects them by region, which lets the same slicer filter both datasets.

## 2. Sales ETL and incremental loading

The Jupyter notebook runs the pipeline three times. It loads the initial sales file, processes a follow-up file, and then replays the follow-up file to check how the loader handles records it has already seen.

1. **Read the JSON.** Python reads the UTF-8 JSON array and parses fractional numbers as `Decimal`. The initial file contains 600 rows, including the five assignment examples and synthetic variations. The follow-up file contains 154 rows.
2. **Clean and validate each row.** The notebook flattens the nested `product` object into columns, checks required fields and positive integer quantities, and converts supported date formats to UTC. A missing discount defaults to zero. Prices and sales amounts are stored in cents, and discounts are stored in basis points. Net sales are rounded to the nearest cent after applying the discount.
3. **Log rejected rows and duplicates.** The log captures the source file, row position, transaction ID, and reason for rejection. When a transaction ID appears more than once in a batch, the notebook keeps the first valid row. It logs later valid occurrences and indicates whether their values differ.
4. **Load the database.** The SQL script creates the `sales` and `etl_runs` tables. The notebook puts valid rows into a temporary staging table, then compares them with stored rows by `transaction_id`. It inserts new IDs, updates existing rows when their SHA-256 `row_hash` changes, and skips rows with the same hash. The sales changes and run history are committed together.

| Run | Read | Inserted | Updated | Unchanged | Duplicates | Rejected |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Initial load | 600 | 599 | 0 | 0 | 0 | 1 |
| Incremental load | 154 | 150 | 1 | 1 | 1 | 1 |
| Replay | 154 | 0 | 0 | 152 | 1 | 1 |

The final database contained **749 transactions** and three audit records. The replay made zero changes to the sales table. The loader can accept late-arriving transactions because it compares IDs and hashes instead of using the sale date as a cutoff. Corrections follow file arrival order, so an older file can overwrite a newer correction if they arrive out of sequence. A source record would need to explicitly indicate a deletion for the pipeline to apply one.

![Jupyter notebook output showing the initial, incremental, and replay runs](screenshots/sales-incremental-load.png)

**Run it locally.** Open `sales_etl.ipynb` from the Task 1 folder. Install the dependencies from `requirements.txt` in the Python environment used by Jupyter, then choose **Run All**. The notebook prints the database and log paths. Each full demo uses a fresh output folder. To process successive batches against the same data, reuse a persistent database path.

## 3. Database schema and analytical SQL

Task 1 stores the sales in a flat SQLite table to simplify loading and auditing. Task 2 uses a separate SQLite database with three related tables.

| Table | Keys | What it stores |
| --- | --- | --- |
| `customers` | Primary key `customer_id` | One row per customer ID in the sales data |
| `products` | Primary key `product_id` | One row per product, with its name and category |
| `transactions` | Primary key `transaction_id`, foreign keys `customer_id` and `product_id` | One row per source transaction, with its timestamp, region, quantity, unit price, and discount |

The transaction table keeps the price charged at the time of the sale and the region where it occurred. Generated columns calculate the UTC sale month and net transaction value from the stored fields. The demo enables foreign key checks when it opens the database.

### Query results

| Query | Sample result |
| --- | --- |
| Total sales by region and category | Electronics sales in East totaled **$294,297.00** |
| Top five products by revenue | Laptop led at **$879,591.02**. Four products had validated sales |
| Monthly sales trend | May 2023 sales totaled **$68,304.48** |
| Average discount per region | West averaged **6.02%**, with each transaction counted once |
| Transactions over $1,000 | **281** transactions had a net value greater than $1,000 |

### What the indexes changed

| Index | What SQLite showed in `EXPLAIN QUERY PLAN` |
| --- | --- |
| `idx_transactions_customer` | SQLite used the index to find transactions for a customer |
| `idx_transactions_product` | SQLite used the index to find transactions for a product |
| `idx_transactions_month_value` | SQLite scanned the index in month order and avoided building a temporary B-tree for grouping |
| `idx_transactions_total_value` | SQLite used an index range search for transactions over the threshold |

These observations show how SQLite accessed the data. Measuring elapsed time would require a benchmark with representative volumes and workloads. The complete query results and plans are in `sample_outputs.md` in the Task 2 project.

**Run it locally.** From the Task 2 folder, run `python run_demo.py` for an in-memory demo. Run `python run_demo.py --database task2.db` to create a new database file. The demo loads 12 sales customer IDs, four products, and 749 transactions.

## 4. SSIS customer pipeline

The SSIS package loads the customer JSON into SQL Server. The setup script, `sql/setup.sql`, creates the staging tables, final tables, and stored procedures in `CustomerEtlDemo`.

### Control flow

| Task | What happens |
| --- | --- |
| **01 Extract JSON to staging** | An Execute SQL Task calls `dbo.StageCustomerJson`. SQL Server reads the UTF-8 JSON file and uses `OPENJSON` to parse the records and assign source row numbers. `dbo.CustomerBatch` records information about the file, and `dbo.CustomerInput` holds the parsed rows. |
| **02 Normalize and route customers** | An OLE DB Source reads the staged rows. A Derived Column transformation trims and uppercases customer IDs and trims and lowercases email addresses. A Conditional Split sends rows with an empty `ValidationError` to `dbo.CustomerValid` and the remaining rows to `dbo.CustomerRejected`. |
| **03 Publish customers and errors** | An Execute SQL Task calls `dbo.PublishCustomerBatch`. It checks that the accepted and rejected branches account for all staged rows. It inserts new customers, updates changed customers in `dbo.Customers`, and writes rejections to `dbo.ErrorLog`. These changes commit together. |

![SSIS control flow showing extraction, routing, and publication](screenshots/ssis-control-flow.png)

*Control flow diagram based on the package definition.*

### Data validation

The pipeline requires a valid customer ID, name, and join date. Email is optional. When supplied, it must pass a basic format check. Loyalty points must be a nonnegative integer and default to zero when missing or null. A missing or blank region becomes `Unknown`.

If a customer ID is repeated, the first otherwise-valid row is accepted. The package records the reasons for each rejection. One rejected row can have more than one reason.

![SSIS data flow showing the source, Derived Column, Conditional Split, and destinations](screenshots/ssis-data-flow.png)

*Data flow diagram based on the package definition.*

### Configuration and restart

| Package parameter | What it controls |
| --- | --- |
| `pJsonPath` | The full path to the JSON file as seen by SQL Server. The extraction task gets this value through `User::InputJsonPath` |
| `pSqlConnectionString` | The OLE DB connection to the SQL Server database |
| `pCheckpointFile` | The full path to the checkpoint file on the SSIS host |

When the same batch is retried, SSIS can read the checkpoint and skip tasks that already completed. A failed Data Flow Task starts again from the beginning of that task. The demo uses shared staging tables, so keep the staged data in place during a retry and run one package execution at a time.

![Visual Studio showing SSIS resuming at Task 02 before a destination validation error](screenshots/ssis-checkpoint-restart.png)

*This run shows the checkpoint in action. SSIS resumed at Task 02 and then stopped on an OLE DB destination validation error.*

### Results and verification

The independent validation script, `verify_input.py`, produced the following reference counts for a clean first run.

| Measure | Expected count |
| --- | ---: |
| JSON source rows | 105 |
| Accepted rows | 60 |
| Rejected rows | 45 |
| Final customer rows | 60 |
| Validation log rows for the file | 45 |

![Reference results from independent validation of the customer JSON](screenshots/ssis-expected-results.png)

*At the time of this documentation snapshot, checkpoint restart had been observed. The final SQL Server publication and SSMS results grid were still pending verification.*

**Run it locally.** In SSMS, select `CustomerEtlDemo` and run `sql/setup.sql`. Import `CustomerJson.dtsx` into an Integration Services project in Visual Studio, set the three package parameters, and execute the package. After the package finishes, run `sql/results.sql` in `CustomerEtlDemo` to check the counts. The Task 3 README covers the Windows setup in more detail.

## 5. Power BI dashboard

The dashboard includes a bar chart for sales by region, a monthly sales line chart, a Top 5 products table, KPI cards, and a donut chart for loyalty points by region. The Region slicer filters both sales and loyalty. Calendar and Products filter the sales data. The customer portion of the model contains anonymous keys, cleaned regions, and loyalty points.

![Offline preview of the sales and customer dashboard](screenshots/power-bi-dashboard-preview.png)

*This preview uses independently checked sample figures. A native Power BI Desktop screenshot and `.pbix` export were still pending verification when this documentation snapshot was prepared.*

### What the data shows

- Net sales totaled **$1,118,820.90** across **749 transactions**. The average sale was **$1,493.75**, and **281 transactions** exceeded $1,000 after discounts.
- **North** led at **$368,811.05**, followed by **West** at **$362,871.36**. **Laptop** accounted for **$879,591.02**, about **78.6%** of total net sales.
- Sales for 2024 reached **$351,353.95** through **June 15, 2024**. The June total covers only the first half of the month.
- The **60** accepted customer records held **51,255,488 loyalty points**. Customers in the **Unknown** region accounted for **69.9%** of those points, which limits how much the regional breakdown can tell us.

### DAX measures

| Measure | How it works |
| --- | --- |
| Total Sales | Adds net sales in cents and divides by 100 to display dollars |
| Average Sale per Transaction | Divides Total Sales by the number of distinct transactions in the current selection |
| Total Loyalty Points | Adds the loyalty balances for the selected customers |
| High-Value Transactions | Counts distinct transactions with a net value greater than 100,000 cents |
| Sales YTD | Sums sales from January 1 through the latest sale date in the current selection, keeping the region and product filters |
| Total Customers | Counts distinct anonymous customer keys in the current selection |

**Open the project.** Keep `SalesAndCustomers.pbip` alongside the report and semantic model folders. Open it in Power BI Desktop and refresh the embedded model if needed. Clear the Region slicer to compare the dashboard with `verified-results.json`. Use **File → Save as** to export a native `.pbix` file.

## 6. Challenges and how they were handled

| What happened | How it was handled |
| --- | --- |
| The sales JSON included nested objects, mixed date formats, and missing fields | The notebook flattened the product details, normalized dates to UTC, and logged records that failed validation. |
| Sales amounts needed consistent rounding, and some transactions appeared more than once | The pipeline used integer cents and basis points for calculations. Transaction IDs and row hashes determined which rows to insert, update, or skip. |
| SQL Server reported a syntax error around `RowCount` | The setup and results queries were corrected to use `[RowCount]`. The setup script can be rerun to create missing objects after a partial setup. |
| The local SQL Server certificate was untrusted, and the package initially could not find the JSON file | The localhost development connection was configured for the local certificate, and `pJsonPath` was corrected to point to the actual file. A later run completed extraction. |
| SSIS completed extraction but stopped before the data flow | The precedence constraint expressions were corrected so the package could proceed to Task 02. |
| The OLE DB source failed validation | The missing matching columns were added to the source error output. The next run reached destination validation. |
| An OLE DB destination reported an invalid error or truncation disposition | The proposed fix was to remove `truncationRowDisposition="FailComponent"` from both destination inputs and keep `errorRowDisposition="FailComponent"`. A successful rerun was still pending at the time of the snapshot. |
| The results script ran against `master` and could not find the tables | Running it in `CustomerEtlDemo` resolved the object error. At that point, the grid showed 105 staged rows and zero published customers. |
| Sales and loyalty used separate sets of customer IDs | The Power BI model used Region to filter both datasets and kept their customer counts separate. |

## 7. Production deployment suggestions

1. **Version and automate deployments.** Keep the Python code, SQL migrations, SSIS project, and Power BI definitions in version control. Run validation and replay tests in CI. Deploy the SSIS project to `SSISDB`, configure environment references, and schedule it through SQL Server Agent where available. [Microsoft SSIS deployment guide](https://learn.microsoft.com/en-us/sql/integration-services/packages/deploy-integration-services-ssis-projects-and-packages)
2. **Protect files and credentials.** Use durable, access-controlled storage for input files. Give service identities only the file and database permissions they need. Use trusted server certificates, keep credentials out of project files, and define retention periods for customer data and rejection logs.
3. **Make batches easier to recover.** Add a batch ID to every staging table and give each SSIS execution its own checkpoint path. Track the source file hash, version, arrival time, and status. Define how to handle duplicate deliveries, late corrections, and explicit deletions. Test partial and full retries before running batches concurrently.
4. **Test with realistic volumes.** Process large inputs in bounded batches or use an upstream format that can be streamed. Benchmark database writes, index usage, and query times. Consider a managed database for sales if concurrency or operational needs grow beyond the demo.
5. **Monitor and reconcile each run.** Track run duration, incoming and published row counts, rejection rates, and the last successful load. Alert when a batch fails or counts fail to reconcile. Keep enough run metadata to trace report figures back to the source batch.
6. **Refresh Power BI after publishing the data.** Replace the embedded demo snapshot with approved reporting views. Publish to a managed workspace and refresh after the pipeline commits. Use an enterprise gateway when the Power BI service cannot directly reach an on-premises source. Check report totals and slicer behavior after each release. [Microsoft Power BI refresh guide](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-data)
