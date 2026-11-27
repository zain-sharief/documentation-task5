# Sales and Customer Analytics Pipeline

## 1. Solution overview

This project processes two JSON sources and presents sales and customer insights in Power BI. Python and SQLite handle the sales demo, SQL Server Integration Services (SSIS) handles the customer pipeline, and Power BI reports on both populations through a shared Region dimension.

| Task | Input | Implementation | Output |
| --- | --- | --- | --- |
| 1. Sales ETL | `sales_data.json` and `sales_incremental.json` | `sales_etl.ipynb` and SQLite `schema.sql` | Incrementally loaded `sales.db`, run audit rows, and `etl.log` |
| 2. Database design and reporting | Validated sales exported as three CSV files | `schema.sql`, `indexes.sql`, `queries.sql`, and `run_demo.py` | Normalized SQLite database, five query results, and index plans |
| 3. Customer ETL | `customer_data.json` | `CustomerJson.dtsx` with SQL Server setup and results scripts | Customer master, rejected rows, and error log in `CustomerEtlDemo` |
| 4. Power BI | Validated sales and products, plus customer rows that pass the Task 3 rules | `SalesAndCustomers.pbip`, embedded semantic model, and `measures.dax` | Dashboard project, offline preview, and independently verified reference figures |

Task 2 uses an export of the final Task 1 sales database. The Task 4 demo uses an embedded snapshot of the sales and customer data. A local SSIS rerun does not refresh that snapshot. The sales and customer source IDs refer to separate populations. Region lets the dashboard compare the two datasets at an aggregate level.

## 2. Sales ETL and incremental loading

1. **Extract.** The notebook reads the UTF-8 JSON array with Python's `json` module and parses fractional numbers as `Decimal`. The initial file contains 600 rows, including the five supplied examples and synthetic variations. A second file contains 154 rows for incremental and replay testing.
2. **Validate and transform.** The notebook flattens the nested `product` object, requires transaction and customer IDs and other essential text, checks for a positive integer quantity, and normalizes supported date formats to UTC. It defaults a missing discount to zero, stores currency as integer cents and the discount as basis points, and rounds net sales to the nearest cent after applying the discount.
3. **Route invalid and duplicate rows.** The log records the source file, record position, transaction ID, and rejection reason. For repeated transaction IDs within a batch, the first valid occurrence wins. Later valid occurrences are logged as duplicates, with an indicator for conflicting values.
4. **Load.** `schema.sql` creates `sales` and `etl_runs` in SQLite. The notebook stages validated rows in a temporary table. For each `transaction_id`, it inserts a new key, updates an existing key when its SHA-256 `row_hash` changes, or skips a matching row. The hash is computed from normalized business values. The sales changes and run summary commit together.
5. **Verify.** The notebook processes the initial file, the incremental file, and a replay of the second file against the same database. It creates a fresh output directory for each full demo. For successive operational batches, reuse a persistent database path.

| Run | Read | Inserted | Updated | Unchanged | Duplicate | Rejected |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Initial load | 600 | 599 | 0 | 0 | 0 | 1 |
| Incremental load | 154 | 150 | 1 | 1 | 1 | 1 |
| Replay | 154 | 0 | 0 | 152 | 1 | 1 |

The executed notebook ended with **749 transactions** and three committed audit records. The loader accepts late-arriving transactions because it compares transaction IDs and hashes across each input batch. Corrections are applied in arrival order, so an older file can overwrite a newer correction if files arrive out of sequence. Deletions would require an explicit source signal.

![Executed Jupyter notebook showing the three ETL runs](screenshots/sales-incremental-load.png)

**Run locally.** Open `sales_etl.ipynb` in Jupyter from the extracted Task 1 folder, install the dependencies in `requirements.txt` in the selected Python environment, then choose **Run All**. The notebook prints the paths to the generated database and log.

## 3. Relational schema and analytical SQL

Task 1 uses a flat SQLite table for ingestion and auditing. Task 2 organizes the accepted sales into three related tables. The two databases have separate setup scripts.

| Table | Grain and keys | Purpose |
| --- | --- | --- |
| `customers` | One row per sales customer, PK `customer_id` | References the IDs available in the sales data |
| `products` | One row per product, PK `product_id` | Stores each product name and category once |
| `transactions` | One row per transaction, PK `transaction_id`, FKs `customer_id` and `product_id` | Stores transaction time, sales region, quantity, historical unit price, and discount |

The transaction table exposes generated columns for the UTC sale month and net transaction value. Historical unit price stays on the transaction because the amount charged can vary over time. Sales region also stays on the transaction because it describes the sale. Both foreign keys are enforced by the demo connection.

| Analytical query | Sample result |
| --- | --- |
| Sales by region and category | East Electronics totaled **$294,297.00** |
| Top five products by net revenue | Laptop led at **$879,591.02**. Four products had validated sales |
| Monthly sales trend | May 2023 totaled **$68,304.48** |
| Average discount percentage by region | West averaged **6.02%**. Each transaction receives equal weight |
| Transactions over $1,000 net | **281**, using a strict greater-than threshold |

| Index | Impact observed in `EXPLAIN QUERY PLAN` |
| --- | --- |
| `idx_transactions_customer` | Customer lookups used an index search |
| `idx_transactions_product` | Product lookups used an index search |
| `idx_transactions_month_value` | The monthly aggregation scanned the index in month order and avoided a temporary grouping B-tree |
| `idx_transactions_total_value` | The amount threshold used an index range search |

These are query-plan observations. Elapsed-time improvements should be measured with production-like data and workloads. The full reference results are in Task 2's `sample_outputs.md`.

**Run locally.** From the Task 2 folder, run `python run_demo.py` for an in-memory demo or `python run_demo.py --database task2.db` to create a new database file. The runner loads 12 sales customers, four products, and 749 transactions.

## 4. SSIS customer pipeline

`sql/setup.sql` creates the SQL Server tables and procedures in `CustomerEtlDemo`. The customer target is `dbo.Customers`, keyed by `CustomerId`. `dbo.CustomerBatch` records the staged file metadata and `dbo.CustomerInput` holds parsed rows. `dbo.CustomerValid` and `dbo.CustomerRejected` hold the two data-flow branches. `dbo.ErrorLog` records rejected source rows and batch errors when SQL Server is available.

### Control flow

| Task | What happens |
| --- | --- |
| **01 Extract JSON to staging** | An Execute SQL Task calls `dbo.StageCustomerJson`. SQL Server reads the UTF-8 file and uses `OPENJSON` to parse the array and assign source row numbers. |
| **02 Normalize and route customers** | The Data Flow Task reads the staged rows with an OLE DB Source. Derived Column trims and uppercases IDs and trims and lowercases email addresses. Conditional Split routes records with an empty `ValidationError` to the valid destination. Other rows go to the rejected destination. |
| **03 Publish customers and errors** | An Execute SQL Task calls `dbo.PublishCustomerBatch`. It checks that all staged rows are accounted for, inserts new customers, updates changed customers, and logs the rejected rows. Publication and validation-error inserts commit together. |

![Control flow diagram rendered from CustomerJson.dtsx](screenshots/ssis-control-flow.png)

*Control flow design rendered from the package definition.*

### Data flow and validation

The pipeline checks for a valid customer ID, customer name, join date, and nonnegative integer loyalty points. An email is optional, and a supplied email must match the pipeline's basic format check. Missing or null loyalty points default to zero. Missing or blank regions become `Unknown`. The first otherwise-valid occurrence of a repeated customer ID is accepted. A single rejected row may have several reason codes.

![Data flow diagram showing the source, derived column, conditional split, and destinations](screenshots/ssis-data-flow.png)

*Data flow design rendered from the package definition.*

### Configuration and restart

| Package parameter | What it controls |
| --- | --- |
| `pJsonPath` | Full JSON file path as seen by SQL Server. `User::InputJsonPath` supplies the path to the extraction task |
| `pSqlConnectionString` | The OLE DB connection to SQL Server |
| `pCheckpointFile` | The checkpoint file path on the SSIS host |

The package saves checkpoints and uses the existing checkpoint when retrying the same batch. A completed extraction can be skipped on restart and the failed Data Flow Task starts again from its beginning. The demo uses shared staging tables, so keep staging intact between retries and run one package execution at a time.

![Visual Studio execution showing restart from a checkpoint at Task 02 and a destination validation failure](screenshots/ssis-checkpoint-restart.png)

*Live execution screenshot. SSIS resumed at Task 02. The captured run then stopped on OLE DB destination validation.*

### Results and verification

| Measure | Independently verified expectation for a clean first run |
| --- | ---: |
| JSON source rows | 105 |
| Accepted rows | 60 |
| Rejected rows | 45 |
| Final customer rows | 60 |
| Validation log rows for the file | 45 |

![Expected customer validation results from the independent verifier](screenshots/ssis-expected-results.png)

*Reference results from `verify_input.py`. The latest live run shown above confirms checkpoint restart. Successful SQL Server publication and the final live SSMS grid are still pending verification.*

**Run locally.** In SSMS, select `CustomerEtlDemo` and execute `sql/setup.sql`. Import `CustomerJson.dtsx` into an Integration Services project in Visual Studio, set the three parameters, and execute the package. Once Tasks 02 and 03 complete successfully, run `sql/results.sql` in `CustomerEtlDemo` and capture the first grid. The Task 3 README gives the Windows setup and screenshot steps. The troubleshooting table below records edits made or proposed for the imported package during the demo.

## 5. Power BI dashboard and insights

The dashboard includes a bar chart for sales by region, a monthly trend line, a Top 5 product revenue table, cards for customer count and average transaction value, and a loyalty points donut by region. A shared Region slicer filters both datasets. The Calendar and Products dimensions filter sales. The customer dataset uses anonymous keys, cleaned regions, and loyalty points.

![Offline Power BI dashboard preview using the verified sample data](screenshots/power-bi-dashboard-preview.png)

*Offline preview of the report design using the independently verified sample figures. A native Power BI Desktop screenshot and `.pbix` export are pending verification.*

- Net sales were **$1,118,820.90** across **749 transactions**, with a **$1,493.75** average and **281** transactions over $1,000.
- **North** led regional revenue at **$368,811.05**, followed by **West** at **$362,871.36**. **Laptop** contributed **$879,591.02**, or about **78.6%** of sales in the demo.
- Calendar-year sales through **June 15, 2024** were **$351,353.95**. June covers only part of the month, so its total should be read in that context.
- The **60** accepted customer records represent **51,255,488** loyalty points. **Unknown** accounts for **69.9%** of those points. Improving region completeness would make the loyalty breakdown more informative.

| DAX measure | Calculation |
| --- | --- |
| Total Sales | Sum net sales in cents and divide by 100 |
| Average Sale per Transaction | Divide Total Sales by the distinct transaction count in the current filter context |
| Total Loyalty Points | Sum points from accepted customer rows in the current selection |
| High-Value Transactions | Count distinct transactions with net value strictly above 100,000 cents |
| Sales YTD | Accumulate net sales from January 1 through the latest sale date in the current context, keeping region and product filters |
| Total Customers | Count distinct anonymous customer keys |

**Run locally.** Keep the `.pbip` file and its report and semantic model folders together. Open `SalesAndCustomers.pbip` in Power BI Desktop, refresh the embedded model if needed, and compare the report with `verified-results.json`. Use **File → Save as** to export the native `.pbix`.

## 6. Challenges and solutions

| Challenge | Response |
| --- | --- |
| Nested JSON, mixed date formats, and missing sales fields | Flattened product data, normalized timestamps, applied explicit validation rules, and recorded rejected rows with reasons. |
| Currency rounding and duplicate or corrected transactions | Used integer cents and basis points, with a deterministic net-sales calculation. Transaction keys and row hashes distinguish inserts, changes, and replays. |
| SQL Server treated `RowCount` as a keyword | Delimited the column as `[RowCount]` in the setup and results scripts. The revised setup can be rerun to create missing objects after a partial setup. |
| Local SQL connection reported an untrusted certificate, and the extraction task initially could not find the JSON file | Configured the localhost development connection to trust its server certificate and corrected the JSON path to point at the actual file. Later progress showed that extraction completed. |
| Extract completed but the routing task initially did not run | Corrected the precedence constraint expression settings in the local package. The subsequent execution reached Task 02. |
| The OLE DB source output failed metadata validation | Added matching error-output columns in the imported package. The subsequent run progressed to destination validation. |
| OLE DB destination failed with an invalid error or truncation disposition | The proposed repair removes the destination input's explicit `truncationRowDisposition="FailComponent"` from both OLE DB destinations while retaining `errorRowDisposition="FailComponent"`. A successful rerun is pending. |
| SSMS initially queried `master` and showed an invalid object error | Executed `sql/results.sql` in `CustomerEtlDemo`. The query succeeded and showed 105 staged rows. All publication counts remained zero in that capture. |
| Sales and loyalty use separate customer ID populations | Related both datasets through Region. Treat sales customer counts and loyalty customer counts as distinct measures. |

## 7. Suggestions for production deployment

1. **Automate and version deployments.** Put notebook or extracted Python modules, SQL migrations, the SSIS project, and Power BI project definitions under version control. Run validation and replay tests in CI. Deploy the SSIS project to `SSISDB`, use environment references for configuration, and schedule package execution through SQL Server Agent where available. [Microsoft SSIS project deployment](https://learn.microsoft.com/en-us/sql/integration-services/packages/deploy-integration-services-ssis-projects-and-packages)
2. **Use managed storage, credentials, and access controls.** Land input files in a durable restricted location. Assign separate service identities for file reads and database writes, use approved server certificates, and keep credentials out of project files. Restrict access to customer data and rejection records, and set explicit retention policies for both.
3. **Make batches independently recoverable.** Introduce a batch ID on every customer staging table and a dedicated checkpoint path per execution. Track source file hash, source version, arrival time, and status. Define how to handle late corrections, duplicate file deliveries, and explicit deletions. Test full and partial retries before allowing concurrent batch runs.
4. **Scale ingestion and test indexes.** For large files, use bounded batches or an upstream format that can be streamed. Benchmark representative volumes, tune database write batch sizes and indexes, and evaluate a managed relational database for the sales workload when concurrency and operations require it.
5. **Monitor and reconcile both pipelines.** Capture run duration, row counts, rejection rates, and last successful load. Alert on failed batches and mismatched counts. Retain the metadata needed to trace a staged row or report figure back to its source batch.
6. **Refresh Power BI after data publication.** Replace the demo's embedded data with approved reporting views, publish to a managed workspace, and refresh the semantic model after validated batches commit. Configure an enterprise gateway if the Power BI service cannot directly reach the on-premises source. Validate report totals and filter behavior after each release. [Power BI data refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-data)
