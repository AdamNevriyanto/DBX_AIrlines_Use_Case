# Level 1: Batch medallion on flight data, and Delta Lake ACID

**Status:** Not started.

## TL;DR

- **What you build:** a batch medallion pipeline on real US flight data. Monthly BTS on-time CSV files land in the volume, `COPY INTO` loads them into bronze, `MERGE` upserts clean typed rows into silver, and gold holds monthly carrier and route performance. A Lakeflow job runs all three steps as `airlines-jobs-sp`.
- **What you learn:** what ACID means for Delta Lake and how the transaction log delivers it, idempotent loads (`COPY INTO`, `MERGE`), table constraints that reject bad data atomically, time travel and `RESTORE`, `DESCRIBE HISTORY`, and reconciling row counts across layers.
- **Cost and time:** about 3 to 4 hours. Cost is low: two monthly files of about 250 MB each in S3, and a few minutes of Serverless compute per run.

**Why plain SQL here, when you already know Lakeflow Declarative Pipelines?** In DE-Technical-Use-Case scenario 03 the pipeline framework did the incremental work for you. Here you write each step by hand: you choose how bronze stays idempotent, how silver deduplicates, and how gold is rebuilt. L5 rebuilds this with Spark Declarative Pipelines, and the comparison will show you exactly what the framework automates. That is also the foundation for the L11 ingestion framework.

## Flow diagram

```mermaid
flowchart LR
  BTS["BTS website: monthly on-time CSV (zip)"]
  PC["Your PC: unzip"]
  subgraph UC["Unity Catalog: catalog airlines"]
    VOL["Volume raw.landing/bts_ontime/"]
    BR["bronze.bts_ontime (all strings, COPY INTO)"]
    SI["silver.flights (typed, deduplicated, MERGE, constraints)"]
    G1["gold.carrier_monthly_performance"]
    G2["gold.route_monthly_performance"]
  end
  JOB["Job airlines-l1-batch-medallion-job (run as airlines-jobs-sp)"]
  BTS --> PC -->|"databricks fs cp"| VOL
  VOL -->|"COPY INTO: only new files"| BR
  BR -->|"MERGE on business key"| SI
  SI -->|"INSERT OVERWRITE"| G1
  SI -->|"INSERT OVERWRITE"| G2
  JOB -.->|"task 1"| BR
  JOB -.->|"task 2"| SI
  JOB -.->|"task 3"| G1
```

## Prerequisites

- Level 0 completed: catalog `airlines`, schemas `raw`, `bronze`, `silver`, `gold`, volume `airlines.raw.landing`, service principal `airlines-jobs-sp` with its grants, and the Databricks CLI profile `airlines`.
- About 1 GB of free disk space on your PC for the downloads.

### Source data

**BTS Reporting Carrier On-Time Performance (1987 to present)**, published by the US Department of Transportation. One row per domestic flight operated by a large US carrier: date, carrier, flight number, origin, destination, scheduled and actual times, delays and their causes, cancellations and diversions. About 500,000 to 600,000 rows per month, about 110 columns.

| Item | Value |
| --- | --- |
| Table page | https://www.transtats.bts.gov/Tables.asp?QO_VQ=EFD |
| Months used | Two recent consecutive months that BTS has published, for example July and August 2026. BTS publishes with a delay of about two to three months. |
| Format | ZIP containing one CSV file with a header row |

### Paths

| Purpose | Path |
| --- | --- |
| Landing folder for BTS files | `/Volumes/airlines/raw/landing/bts_ontime/` |
| Same place in S3 | `s3://de-use-cases/dbx-airlines/landing/bts_ontime/` |
| Notebooks in your repository | `L1-batch-medallion/notebooks/` |

## Key concepts

| Concept | Simple explanation | Analogy |
| --- | --- | --- |
| Transaction | A group of changes that happens completely or not at all | A bank transfer: money leaves one account only if it arrives in the other |
| ACID | **A**tomicity (all or nothing), **C**onsistency (rules always hold), **I**solation (concurrent work does not see half-done changes), **D**urability (once committed, it stays) | The four promises of a reliable ledger |
| Delta transaction log (`_delta_log`) | An ordered list of JSON commit files next to the data files. A table version is the set of data files the log says are current. A write only "happens" when its commit file is written. | A ledger: a payment exists only when it is written in the book |
| Optimistic concurrency | Writers do not lock the table. Each writer prepares its files, then tries to commit. If another commit changed the same data in between, the later one fails and must retry. | Two people editing a shared doc; the second save warns of a conflict |
| Snapshot isolation | A reader sees the table as of one version, even if writes commit while it reads | Reading yesterday's printed newspaper while today's is being printed |
| Idempotent load | Running the same load twice gives the same result as running it once | Pressing a lift button twice still calls one lift |
| `COPY INTO` | SQL command that loads files into a Delta table and remembers which files it already loaded | A guest list: a guest already checked in is not checked in again |
| `MERGE` | Upsert: update rows that match a key, insert rows that do not | Updating a contact list from a new export without making duplicates |
| Business key | The columns that identify one real-world thing; here one flight leg | A passport number for a flight |
| `CHECK` constraint | A rule every row must satisfy; a write with one bad row fails completely | A bouncer who turns away the whole group if one person has no ticket |
| Time travel | Query an older version of a table with `VERSION AS OF` or `TIMESTAMP AS OF` | Looking at an older page of the ledger |
| `RESTORE` | Make an older version the current one, as a new commit | An "undo" that is itself written in the ledger |

## Objects created

| Name | Type | Purpose |
| --- | --- | --- |
| `landing/bts_ontime/` | Folder in the volume | Raw BTS CSV files, one subfolder per month |
| `airlines.bronze.acid_lab` | Managed table | Tiny table for the ACID experiments in step 4 |
| `airlines.bronze.bts_ontime` | Managed table | BTS rows exactly as in the files, all columns as strings, plus load metadata |
| `airlines.silver.flights` | Managed table | Typed, renamed, deduplicated flights with constraints |
| `airlines.gold.carrier_monthly_performance` | Managed table | On-time rate, delays and cancellations per carrier and month |
| `airlines.gold.route_monthly_performance` | Managed table | Flights, delays and cancellations per route and month |
| `01_bronze_bts_ontime`, `02_silver_flights`, `03_gold_performance` | SQL notebooks | One notebook per layer |
| `airlines-l1-batch-medallion-job` | Lakeflow job | Runs the three notebooks in order as `airlines-jobs-sp` |

## Step-by-step guide

### Step 1. Start the level branch and a Git folder

**Goal.** Work on a branch, and write notebooks in Databricks so they are saved to your repository.

**Why.** Every level arrives through one pull request. A **Git folder** in Databricks is a clone of your GitHub repository inside the workspace: notebooks you write there can be committed and pushed from the Databricks UI, so the code lives in Git, not only in your personal workspace folder.

**Do it.**

1. On your PC, in Git Bash, commit the L0 quiz update on the new branch:

   ```bash
   git switch main
   git pull --ff-only origin main
   git switch -c level/01-batch-medallion
   git add L0-setup/README.md
   git commit -m "docs: add L0 interview quiz"
   git push -u origin level/01-batch-medallion
   ```

2. In Databricks, open **Workspace > Home > Create > Git folder**:

   | Setting | Value |
   | --- | --- |
   | Git repository URL | `https://github.com/AdamNevriyanto/DBX_Airlines_Use_Case.git` |
   | Git provider | GitHub |
   | Folder name | `DBX_Airlines_Use_Case` |

3. In the Git folder, switch to the branch `level/01-batch-medallion` with the branch selector at the top.

**Verify.** The Git folder shows `README.md`, `L0-setup/` and the branch name `level/01-batch-medallion`.

**If it fails.** Pushing from Databricks needs a GitHub credential. If **Push** asks for one, link GitHub under **Settings > Linked accounts** (OAuth through the Databricks GitHub app is the simplest).

### Step 2. Download two months of BTS data and land them in the volume

**Goal.** Two raw CSV files in the landing volume, one folder per month.

**Why.**

- **Landing keeps files exactly as received.** If a later step has a bug, you can reprocess from the original files.
- **One folder per month** (`year=2026/month=07/`) makes it obvious what was delivered when, and lets you load or reload one month at a time.
- **Upload with the CLI** instead of the browser: the same command can later run in a script or CI.

**Do it.**

1. Open the [BTS table page](https://www.transtats.bts.gov/Tables.asp?QO_VQ=EFD) and click **Download** next to **Reporting Carrier On-Time Performance (1987-present)**.
2. On the download page, choose the year and month, tick **Prezipped File** (it contains all columns), and click **Download**. Repeat for the next month.
3. Unzip both files. Each ZIP contains one large CSV plus a readme file.
4. Rename the CSVs to `bts_ontime_2026_07.csv` and `bts_ontime_2026_08.csv` (use your months).
5. Upload **only the first month** for now. The second month is used in step 8 to test incremental loading. In PowerShell:

   ```powershell
   databricks fs mkdir dbfs:/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=07 --profile airlines
   databricks fs cp .\bts_ontime_2026_07.csv dbfs:/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=07/ --profile airlines
   databricks fs ls dbfs:/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=07 --profile airlines
   ```

**What each part means.**

- `databricks fs` works with files in volumes (and the old DBFS). The `dbfs:` prefix is how the CLI addresses remote paths, including Unity Catalog volumes under `dbfs:/Volumes/...`.
- `mkdir` creates the folder, including missing parent folders.
- `cp <local> <remote>` uploads one file. A trailing `/` on the target means "into this folder, keep the file name".
- `ls` lists the folder so you can check the size.
- `--profile airlines` uses the login from L0 step 11.

**Verify.** `ls` shows `bts_ontime_2026_07.csv` with a size of a few hundred MB. In a SQL editor:

```sql
LIST '/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=07/';
```

**If it fails.** If **Prezipped File** is not offered, select fields manually and include at least the columns used in step 6. If the upload is slow, that is normal for a few hundred MB.

### Step 3. Look at the raw file before writing any code

**Goal.** Know the columns, their formats and their surprises.

**Why.** In scenario 03 simple `MIN` and `MAX` queries found negative fares and out-of-month dates before any rule was written. Profiling first is how you design silver rules from evidence instead of guesses.

**Do it.** Create the notebook `L1-batch-medallion/notebooks/01_bronze_bts_ontime` in your Git folder, language **SQL**, compute **Serverless**. In the first cell:

```sql
SELECT *
FROM read_files(
  '/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=07/',
  format => 'csv',
  header => true,
  inferSchema => false
)
LIMIT 20;
```

- `read_files` reads files directly, without creating a table. Good for exploring.
- `inferSchema => false` reads every column as a string. You see the raw text exactly as written, for example `"1.00"` for a cancelled flight or `"0600"` for a scheduled time.

Then profile a few columns:

```sql
SELECT
  COUNT(*)                                   AS row_count,
  COUNT(DISTINCT Reporting_Airline)          AS carriers,
  MIN(FlightDate)                            AS first_date,
  MAX(FlightDate)                            AS last_date,
  SUM(CASE WHEN Cancelled = '1.00' THEN 1 ELSE 0 END) AS cancelled_rows,
  SUM(CASE WHEN ArrDelay IS NULL THEN 1 ELSE 0 END)   AS null_arr_delay,
  MIN(CRSDepTime)                            AS min_sched_dep,
  MAX(CRSDepTime)                            AS max_sched_dep
FROM read_files(
  '/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=07/',
  format => 'csv', header => true, inferSchema => false
);
```

**Verify.** Write down: row count, number of carriers, date range, cancelled rows, null arrival delays. Then answer for yourself: **why are some `ArrDelay` values null?** (Hint: compare with `Cancelled` and `Diverted`.)

**If it fails.** `UNRESOLVED_COLUMN` means a column name differs in your file. Run `DESCRIBE QUERY SELECT * FROM read_files(...)` to see the real names and send them to me; later steps use the same names.

> The BTS file ends every line with a trailing comma, so Spark sees one extra, unnamed column, usually called `_c109` or similar. Bronze keeps it (bronze keeps everything); silver ignores it.

### Step 4. ACID lab: see the transaction log at work

**Goal.** See atomicity, consistency, isolation and durability on a tiny table before using them on real data.

**Why.** "Delta Lake is ACID" is a sentence every candidate says. Showing *how* (the log, versions, conflicts) is what interviewers look for.

**Do it.** In a scratch SQL notebook (not committed), run each block and look at the result before the next one.

**4a. Every write is a version.**

```sql
CREATE TABLE IF NOT EXISTS airlines.bronze.acid_lab (
  id     INT    NOT NULL,
  status STRING NOT NULL
);

ALTER TABLE airlines.bronze.acid_lab
  ADD CONSTRAINT valid_status CHECK (status IN ('scheduled', 'departed', 'cancelled'));

INSERT INTO airlines.bronze.acid_lab VALUES (1, 'scheduled'), (2, 'scheduled');
UPDATE airlines.bronze.acid_lab SET status = 'departed' WHERE id = 1;

DESCRIBE HISTORY airlines.bronze.acid_lab;
```

`DESCRIBE HISTORY` lists one row per commit: version 0 is the `CREATE`, 1 the `ADD CONSTRAINT` (a metadata-only commit), 2 the `INSERT`, 3 the `UPDATE`.

`CHECK` constraints are added with `ALTER TABLE` after the table exists; `CREATE TABLE` only accepts informational `PRIMARY KEY`, `UNIQUE` and `FOREIGN KEY` constraints, which Databricks does not enforce. `NOT NULL` is enforced and can be declared inline. Look at the columns `operation`, `operationParameters`, `operationMetrics` (rows written, files added) and `isolationLevel`.

**4b. Atomicity and consistency: one bad row fails the whole write.**

```sql
INSERT INTO airlines.bronze.acid_lab VALUES (3, 'scheduled'), (4, 'landed');
SELECT * FROM airlines.bronze.acid_lab;
DESCRIBE HISTORY airlines.bronze.acid_lab;
```

The `INSERT` fails with `DELTA_VIOLATE_CONSTRAINT_WITH_VALUES` because `landed` is not allowed. Row 3 was valid, but it is **not** in the table either, and history has **no new version**. The data files for the failed write may even have been written to S3, but no commit file points to them, so they do not exist for readers. `VACUUM` later removes such orphan files.

**4c. Time travel and RESTORE.**

```sql
DELETE FROM airlines.bronze.acid_lab;                           -- oops
SELECT * FROM airlines.bronze.acid_lab;                         -- empty
SELECT * FROM airlines.bronze.acid_lab VERSION AS OF 3;         -- the data is still there
RESTORE TABLE airlines.bronze.acid_lab TO VERSION AS OF 3;
SELECT * FROM airlines.bronze.acid_lab;                         -- back
DESCRIBE HISTORY airlines.bronze.acid_lab;
```

`DELETE` did not remove data files; it committed a new version that no longer references them. `RESTORE` is itself a new commit, so the "undo" is auditable. Time travel works only while the old files exist: `VACUUM` removes unreferenced files older than the retention period (7 days by default).

**4d. Isolation, explained.** In `DESCRIBE HISTORY`, `isolationLevel` shows `WriteSerializable`. Delta uses optimistic concurrency: two writers never lock each other; each commits by writing the next numbered commit file, and S3 conditional writes guarantee only one can create a given number. If the second writer's change conflicts with what the first one committed (for example both update the same rows), the second fails with a `ConcurrentModificationException`-type error and must retry. Readers are never blocked: a query reads the snapshot that was current when it started.

**Verify.** Answer for yourself: in 4b, which ACID letters did you just see? In 4c, why could you get the data back after a `DELETE`?

**If it fails.** No common errors. Keep `acid_lab`; it costs nothing and is handy for experiments.

### Step 5. Bronze: load files with COPY INTO

**Goal.** `airlines.bronze.bts_ontime` holds every row of every landed file, as strings, with metadata about where it came from.

**Why.**

- **All strings in bronze.** If BTS changes a format (for example `"1.00"` to `"1"`), bronze still loads; silver handles the conversion. Bronze must never reject source data.
- **Load metadata** (`_source_file`, `_ingested_at`) lets you trace any silver row back to its file and load time.
- **`COPY INTO` is idempotent at file level.** It records which files it has loaded in the table's own state. Running it again skips them. That makes retries safe: if a job fails halfway and reruns, no file is loaded twice.
- **Why not Auto Loader?** You used Auto Loader in scenario 02. `COPY INTO` is the simpler SQL tool for batch loads of thousands of files or fewer; Auto Loader scales to millions of files and streaming. Knowing both, and when to pick each, is a common interview question.

**Do it.** In notebook `01_bronze_bts_ontime`, replace the exploration cells with:

```sql
-- Bronze: BTS on-time files, loaded exactly as received.
-- Idempotent: COPY INTO skips files it has already loaded.

CREATE TABLE IF NOT EXISTS airlines.bronze.bts_ontime
COMMENT 'BTS Reporting Carrier On-Time Performance, raw strings, one row per CSV line';

COPY INTO airlines.bronze.bts_ontime
FROM (
  SELECT
    *,
    _metadata.file_path         AS _source_file,
    _metadata.file_modification_time AS _source_file_modified_at,
    current_timestamp()         AS _ingested_at
  FROM '/Volumes/airlines/raw/landing/bts_ontime/'
)
FILEFORMAT = CSV
PATTERN = 'year=*/month=*/*.csv'
FORMAT_OPTIONS ('header' = 'true', 'inferSchema' = 'false', 'mergeSchema' = 'true')
COPY_OPTIONS ('mergeSchema' = 'true');
```

**What each part means.**

- `CREATE TABLE IF NOT EXISTS` with **no columns** creates an empty placeholder. `COPY INTO` with `mergeSchema` then adds the columns from the files on the first load.
- `FROM (SELECT ... FROM '<path>')` lets you add columns while loading. `_metadata` is a hidden column available on every file read: `file_path`, `file_name`, `file_size`, `file_modification_time`.
- `PATTERN` is a glob filter: only `.csv` files inside `year=*/month=*/` folders. A readme file or a stray `.zip` in landing is ignored.
- `FORMAT_OPTIONS` controls how files are **read**: header row yes, all columns as strings, and `mergeSchema` to combine files whose headers differ.
- `COPY_OPTIONS ('mergeSchema' = 'true')` controls how the **table** evolves: new columns in a future file are added instead of failing the load.

Run it. Then run the `COPY INTO` cell **a second time**.

**Verify.**

```sql
SELECT _source_file, COUNT(*) AS rows_loaded, MIN(_ingested_at) AS loaded_at
FROM airlines.bronze.bts_ontime
GROUP BY _source_file;

DESCRIBE HISTORY airlines.bronze.bts_ontime;
```

- The first run reports `num_affected_rows` equal to the row count from step 3.
- The second run reports **0** rows and the count does not change. That is idempotency.
- History shows a `COPY INTO` operation for the first load.

**If it fails.** `PERMISSION_DENIED` on the volume: you need `READ VOLUME` on `airlines.raw` (you have it as owner). A column name error mentioning invalid characters: send me the message; some BTS exports name the trailing column with an empty string.

### Step 6. Silver: type, clean, deduplicate, and MERGE

**Goal.** `airlines.silver.flights`: one row per flight leg, proper types, snake_case names, rules enforced by constraints.

**Why.**

- **Typed columns** make the data usable: dates as `DATE`, delays as `INT`, flags as `BOOLEAN`.
- **Business key** `(flight_date, carrier_code, flight_number, origin_airport)` identifies one flight leg. The same flight number can fly several legs a day (for example DEN to ORD to BOS), so the origin is part of the key.
- **`MERGE` instead of `INSERT`.** If the same month is reloaded (BTS sometimes republishes corrected files), `MERGE` updates existing flights instead of duplicating them. Silver stays correct no matter how often the job runs.
- **Deduplicate before `MERGE`.** `MERGE` fails if two source rows match the same target row (`DELTA_MULTIPLE_SOURCE_ROW_MATCHING_TARGET_ROW_IN_MERGE`). That protects you from silently picking one at random, so you must decide which row wins: here the most recently ingested.
- **Constraints** turn your profiling results into enforced rules. Thanks to atomicity, a load with one bad row fails completely, and silver never ends up half-loaded.
- **`try_cast` instead of `cast`.** `try_cast('' AS INT)` returns null instead of failing. Use it for columns that can legitimately be empty, like the delay of a cancelled flight.

**Do it.**

**6a. Add the constraints, once.** After the table exists (the first cell of the notebook below creates it), run this **once** in your scratch notebook, not in the job notebook:

```sql
ALTER TABLE airlines.silver.flights
  ADD CONSTRAINT positive_distance CHECK (distance_miles IS NULL OR distance_miles > 0);
ALTER TABLE airlines.silver.flights
  ADD CONSTRAINT valid_cancellation_code CHECK (cancellation_code IS NULL OR cancellation_code IN ('A', 'B', 'C', 'D'));
SHOW TBLPROPERTIES airlines.silver.flights;
```

`CHECK` constraints can only be added with `ALTER TABLE`. Adding one scans the existing rows and fails if any break the rule. Running it again fails with "constraint already exists", which is why it is a one-time setup step rather than part of the recurring job. `SHOW TBLPROPERTIES` shows them stored as `delta.constraints.*`. In L8, setup statements like these move into the bundle deployment.

**6b. The silver notebook.** Create notebook `L1-batch-medallion/notebooks/02_silver_flights` (SQL, Serverless). Run only the `CREATE TABLE` cell first, then do 6a, then run the `MERGE`:

```sql
-- Silver: typed, deduplicated flights. Idempotent: MERGE on the business key.

CREATE TABLE IF NOT EXISTS airlines.silver.flights (
  flight_date            DATE    NOT NULL COMMENT 'Local date of scheduled departure',
  carrier_code           STRING  NOT NULL COMMENT 'Reporting airline IATA-style code, e.g. AA',
  flight_number          STRING  NOT NULL,
  origin_airport         STRING  NOT NULL COMMENT 'Origin airport code, e.g. JFK',
  dest_airport           STRING  NOT NULL,
  tail_number            STRING,
  crs_dep_time           STRING  COMMENT 'Scheduled departure, local time, HHmm',
  dep_time               STRING  COMMENT 'Actual departure, local time, HHmm',
  dep_delay_min          INT     COMMENT 'Negative means early',
  crs_arr_time           STRING,
  arr_time               STRING,
  arr_delay_min          INT     COMMENT 'Null for cancelled and diverted flights',
  is_arr_delayed_15      BOOLEAN COMMENT 'Arrived 15 or more minutes late (the DOT on-time definition)',
  is_cancelled           BOOLEAN NOT NULL,
  cancellation_code      STRING  COMMENT 'A carrier, B weather, C national air system, D security',
  is_diverted            BOOLEAN NOT NULL,
  distance_miles         INT,
  carrier_delay_min      INT,
  weather_delay_min      INT,
  nas_delay_min          INT,
  security_delay_min     INT,
  late_aircraft_delay_min INT,
  _source_file           STRING,
  _ingested_at           TIMESTAMP,
  _updated_at            TIMESTAMP
)
COMMENT 'One row per US domestic flight leg from BTS on-time data';

MERGE INTO airlines.silver.flights AS t
USING (
  SELECT
    to_date(FlightDate)                                    AS flight_date,
    Reporting_Airline                                      AS carrier_code,
    Flight_Number_Reporting_Airline                        AS flight_number,
    Origin                                                 AS origin_airport,
    Dest                                                   AS dest_airport,
    NULLIF(Tail_Number, '')                                AS tail_number,
    lpad(CRSDepTime, 4, '0')                               AS crs_dep_time,
    NULLIF(lpad(DepTime, 4, '0'), '0000')                  AS dep_time,
    CAST(try_cast(DepDelay AS DOUBLE) AS INT)              AS dep_delay_min,
    lpad(CRSArrTime, 4, '0')                               AS crs_arr_time,
    NULLIF(lpad(ArrTime, 4, '0'), '0000')                  AS arr_time,
    CAST(try_cast(ArrDelay AS DOUBLE) AS INT)              AS arr_delay_min,
    try_cast(ArrDel15 AS DOUBLE) = 1                       AS is_arr_delayed_15,
    try_cast(Cancelled AS DOUBLE) = 1                      AS is_cancelled,
    NULLIF(CancellationCode, '')                           AS cancellation_code,
    try_cast(Diverted AS DOUBLE) = 1                       AS is_diverted,
    CAST(try_cast(Distance AS DOUBLE) AS INT)              AS distance_miles,
    CAST(try_cast(CarrierDelay AS DOUBLE) AS INT)          AS carrier_delay_min,
    CAST(try_cast(WeatherDelay AS DOUBLE) AS INT)          AS weather_delay_min,
    CAST(try_cast(NASDelay AS DOUBLE) AS INT)              AS nas_delay_min,
    CAST(try_cast(SecurityDelay AS DOUBLE) AS INT)         AS security_delay_min,
    CAST(try_cast(LateAircraftDelay AS DOUBLE) AS INT)     AS late_aircraft_delay_min,
    _source_file,
    _ingested_at
  FROM airlines.bronze.bts_ontime
  QUALIFY ROW_NUMBER() OVER (
    PARTITION BY FlightDate, Reporting_Airline, Flight_Number_Reporting_Airline, Origin
    ORDER BY _ingested_at DESC
  ) = 1
) AS s
ON  t.flight_date    = s.flight_date
AND t.carrier_code   = s.carrier_code
AND t.flight_number  = s.flight_number
AND t.origin_airport = s.origin_airport
WHEN MATCHED AND s._ingested_at > t._ingested_at THEN UPDATE SET
  t.dest_airport = s.dest_airport, t.tail_number = s.tail_number,
  t.crs_dep_time = s.crs_dep_time, t.dep_time = s.dep_time, t.dep_delay_min = s.dep_delay_min,
  t.crs_arr_time = s.crs_arr_time, t.arr_time = s.arr_time, t.arr_delay_min = s.arr_delay_min,
  t.is_arr_delayed_15 = s.is_arr_delayed_15, t.is_cancelled = s.is_cancelled,
  t.cancellation_code = s.cancellation_code, t.is_diverted = s.is_diverted,
  t.distance_miles = s.distance_miles, t.carrier_delay_min = s.carrier_delay_min,
  t.weather_delay_min = s.weather_delay_min, t.nas_delay_min = s.nas_delay_min,
  t.security_delay_min = s.security_delay_min, t.late_aircraft_delay_min = s.late_aircraft_delay_min,
  t._source_file = s._source_file, t._ingested_at = s._ingested_at, t._updated_at = current_timestamp()
WHEN NOT MATCHED THEN INSERT (
  flight_date, carrier_code, flight_number, origin_airport, dest_airport, tail_number,
  crs_dep_time, dep_time, dep_delay_min, crs_arr_time, arr_time, arr_delay_min,
  is_arr_delayed_15, is_cancelled, cancellation_code, is_diverted, distance_miles,
  carrier_delay_min, weather_delay_min, nas_delay_min, security_delay_min, late_aircraft_delay_min,
  _source_file, _ingested_at, _updated_at
) VALUES (
  s.flight_date, s.carrier_code, s.flight_number, s.origin_airport, s.dest_airport, s.tail_number,
  s.crs_dep_time, s.dep_time, s.dep_delay_min, s.crs_arr_time, s.arr_time, s.arr_delay_min,
  s.is_arr_delayed_15, s.is_cancelled, s.cancellation_code, s.is_diverted, s.distance_miles,
  s.carrier_delay_min, s.weather_delay_min, s.nas_delay_min, s.security_delay_min, s.late_aircraft_delay_min,
  s._source_file, s._ingested_at, current_timestamp()
);
```

**What the important parts mean.**

- `QUALIFY ROW_NUMBER() ... = 1` keeps one row per business key: the most recently ingested. `QUALIFY` filters on a window function, like `HAVING` does for `GROUP BY`.
- `try_cast(Cancelled AS DOUBLE) = 1` turns `"1.00"` into `true` and `"0.00"` into `false`.
- `lpad(CRSDepTime, 4, '0')` turns `"600"` into `"0600"`, in case the file drops leading zeros.
- `WHEN MATCHED AND s._ingested_at > t._ingested_at` only updates when the source row is newer. Rerunning the same data changes nothing.
- Columns starting with `_` are technical metadata, not business data. That convention makes them easy to exclude in gold.

> **Honest trade-off.** This `MERGE` reads **all of bronze** on every run. That is correct and idempotent, but its cost grows with every month loaded. L2 introduces **Change Data Feed** so silver reads only the bronze rows that changed since the last run.

**Verify.** Run the notebook, then:

```sql
-- 1. Reconcile: bronze rows = silver rows + duplicates removed
SELECT
  (SELECT COUNT(*) FROM airlines.bronze.bts_ontime) AS bronze_rows,
  (SELECT COUNT(*) FROM airlines.silver.flights)    AS silver_rows;

-- 2. The key is really unique
SELECT flight_date, carrier_code, flight_number, origin_airport, COUNT(*)
FROM airlines.silver.flights
GROUP BY ALL
HAVING COUNT(*) > 1;

-- 3. Business sanity
SELECT is_cancelled, is_diverted, COUNT(*) AS flights, COUNT(arr_delay_min) AS with_arr_delay
FROM airlines.silver.flights
GROUP BY ALL;
```

- If bronze and silver counts differ, find out why before moving on. Duplicates in the source? Write down the number.
- Query 2 returns no rows.
- Query 3 should show that cancelled and diverted flights have no arrival delay. That answers the question from step 3.

Run the notebook a **second time**. `DESCRIBE HISTORY airlines.silver.flights` shows a second `MERGE` with `numTargetRowsInserted = 0` and `numTargetRowsUpdated = 0`.

**If it fails.** `DELTA_VIOLATE_CONSTRAINT_WITH_VALUES`: real data broke a rule. Good, the constraint did its job. Look at the value in the error message, decide whether the rule or the data is wrong, and tell me. `DELTA_MULTIPLE_SOURCE_ROW_MATCHING_TARGET_ROW_IN_MERGE`: the `QUALIFY` partition does not match the `ON` key.

### Step 7. Gold: monthly carrier and route performance

**Goal.** Two business-ready tables that answer "which airlines and routes are most punctual?"

**Why.**

- **Gold answers questions; it is shaped for the consumer**, not for the source. Analysts should not need to know that cancelled flights have null delays.
- **`INSERT OVERWRITE`** rebuilds the table's content in one atomic commit. Readers see either the old numbers or the new ones, never a mix. With two months of data, a full rebuild takes seconds; incremental gold comes in L5 with materialized views.
- **Why not `CREATE OR REPLACE TABLE`?** It also works, but it replaces the table object and needs ownership. `INSERT OVERWRITE` only needs `MODIFY`, which `airlines-jobs-sp` already has. The table keeps its history, comments and grants.
- **On-time definition.** The US DOT counts a flight as on time when it arrives less than 15 minutes late. Cancelled and diverted flights are not on time.

**Do it.** Create notebook `L1-batch-medallion/notebooks/03_gold_performance`:

```sql
-- Gold: monthly performance per carrier and per route. Full rebuild, atomic.

CREATE TABLE IF NOT EXISTS airlines.gold.carrier_monthly_performance (
  flight_month          DATE   COMMENT 'First day of the month',
  carrier_code          STRING,
  flights               BIGINT,
  on_time_flights       BIGINT,
  on_time_rate          DOUBLE COMMENT 'Share of scheduled flights that arrived less than 15 minutes late',
  avg_arr_delay_min     DOUBLE COMMENT 'Average over flights that arrived',
  cancelled_flights     BIGINT,
  cancellation_rate     DOUBLE,
  diverted_flights      BIGINT,
  _refreshed_at         TIMESTAMP
)
COMMENT 'Monthly on-time performance per carrier';

INSERT OVERWRITE airlines.gold.carrier_monthly_performance
SELECT
  date_trunc('MONTH', flight_date)::DATE                              AS flight_month,
  carrier_code,
  COUNT(*)                                                            AS flights,
  COUNT_IF(NOT is_cancelled AND NOT is_diverted AND NOT is_arr_delayed_15) AS on_time_flights,
  ROUND(COUNT_IF(NOT is_cancelled AND NOT is_diverted AND NOT is_arr_delayed_15) / COUNT(*), 4) AS on_time_rate,
  ROUND(AVG(arr_delay_min), 1)                                        AS avg_arr_delay_min,
  COUNT_IF(is_cancelled)                                              AS cancelled_flights,
  ROUND(COUNT_IF(is_cancelled) / COUNT(*), 4)                         AS cancellation_rate,
  COUNT_IF(is_diverted)                                               AS diverted_flights,
  current_timestamp()                                                 AS _refreshed_at
FROM airlines.silver.flights
GROUP BY ALL;

CREATE TABLE IF NOT EXISTS airlines.gold.route_monthly_performance (
  flight_month          DATE,
  origin_airport        STRING,
  dest_airport          STRING,
  carriers              BIGINT,
  flights               BIGINT,
  avg_dep_delay_min     DOUBLE,
  avg_arr_delay_min     DOUBLE,
  cancelled_flights     BIGINT,
  _refreshed_at         TIMESTAMP
)
COMMENT 'Monthly performance per origin and destination pair';

INSERT OVERWRITE airlines.gold.route_monthly_performance
SELECT
  date_trunc('MONTH', flight_date)::DATE AS flight_month,
  origin_airport,
  dest_airport,
  COUNT(DISTINCT carrier_code)           AS carriers,
  COUNT(*)                               AS flights,
  ROUND(AVG(dep_delay_min), 1)           AS avg_dep_delay_min,
  ROUND(AVG(arr_delay_min), 1)           AS avg_arr_delay_min,
  COUNT_IF(is_cancelled)                 AS cancelled_flights,
  current_timestamp()                    AS _refreshed_at
FROM airlines.silver.flights
GROUP BY ALL;
```

- `date_trunc('MONTH', ...)::DATE` turns any date into the first day of its month. `::DATE` is shorthand for `CAST(... AS DATE)`.
- `COUNT_IF(condition)` counts rows where the condition is true.
- `GROUP BY ALL` groups by every non-aggregated column in the `SELECT`, so you cannot forget one.
- `AVG` ignores nulls, so cancelled flights do not pull the average delay to zero.

**Verify.**

```sql
-- Reconcile: gold flights must equal silver flights
SELECT
  (SELECT SUM(flights) FROM airlines.gold.carrier_monthly_performance) AS gold_carrier_flights,
  (SELECT SUM(flights) FROM airlines.gold.route_monthly_performance)   AS gold_route_flights,
  (SELECT COUNT(*)     FROM airlines.silver.flights)                   AS silver_flights;

-- The answer to the business question
SELECT carrier_code, flights, on_time_rate, avg_arr_delay_min, cancellation_rate
FROM airlines.gold.carrier_monthly_performance
ORDER BY on_time_rate DESC;
```

All three counts are equal. Write down the most and least punctual carrier.

**If it fails.** `DIVIDE_BY_ZERO` cannot happen here because every group has at least one row. If counts differ, a `WHERE` or `JOIN` slipped in.

### Step 8. Load the second month incrementally

**Goal.** Prove the pipeline handles a new delivery correctly and that reruns are safe.

**Why.** A pipeline that works once is a script. A pipeline that handles new data, reruns and failures without duplicates is a pipeline.

**Do it.**

1. Upload the second month:

   ```powershell
   databricks fs mkdir dbfs:/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=08 --profile airlines
   databricks fs cp .\bts_ontime_2026_08.csv dbfs:/Volumes/airlines/raw/landing/bts_ontime/year=2026/month=08/ --profile airlines
   ```

2. Run the three notebooks in order: bronze, silver, gold.
3. Run all three again.

**Verify.**

```sql
SELECT _source_file, COUNT(*) FROM airlines.bronze.bts_ontime GROUP BY ALL;
SELECT flight_month, SUM(flights) FROM airlines.gold.carrier_monthly_performance GROUP BY ALL ORDER BY 1;
DESCRIBE HISTORY airlines.silver.flights;
```

- Bronze has two source files; the July count is unchanged (`COPY INTO` skipped it).
- Gold has two months.
- In silver history, the first new `MERGE` inserted only August rows, and the rerun inserted and updated 0 rows.

Now use time travel on real data: compare the number of flights in silver before and after the August load.

```sql
SELECT COUNT(*) FROM airlines.silver.flights VERSION AS OF <version before the August MERGE>;
SELECT COUNT(*) FROM airlines.silver.flights;
```

### Step 9. Run it as a job with the service principal

**Goal.** One Lakeflow job runs bronze, silver and gold in order as `airlines-jobs-sp`.

**Why.** Notebooks you run by hand are development. A job with dependencies, retries and a non-human identity is production. Tasks depend on each other, so gold never runs on a half-loaded silver.

**Do it.**

1. **Commit the notebooks first.** In the Git folder, click the branch name > **Commit & Push**, message `feat: L1 bronze, silver, gold notebooks`.
2. **Share the notebooks folder** with `airlines-jobs-sp` as **Can Run** (scenario 03 lesson: the service principal must be able to read the code).
3. **Allow yourself to use the service principal.** In the account console or workspace settings, on `airlines-jobs-sp` > **Permissions**, make sure you have **Service Principal: User**. That is what lets you set a job's "Run as" to it.
4. Create the job: **Jobs & Pipelines > Create > Job**:

   | Setting | Value |
   | --- | --- |
   | Job name | `airlines-l1-batch-medallion-job` |
   | Task 1 | `bronze`: Notebook `.../L1-batch-medallion/notebooks/01_bronze_bts_ontime`, Serverless |
   | Task 2 | `silver`: Notebook `02_silver_flights`, depends on `bronze` |
   | Task 3 | `gold`: Notebook `03_gold_performance`, depends on `silver` |
   | Run as | `airlines-jobs-sp` |
   | Retries | 1 retry on each task (safe because every step is idempotent) |
   | Trigger | None for now. L3 adds a file arrival trigger and an AWS Lambda trigger. |

5. Click **Run now**.

**Verify.** All three tasks succeed. In `DESCRIBE HISTORY airlines.silver.flights`, the newest `MERGE` shows `userName` = the service principal's application ID, not your email. That is the auditability point from the L0 quiz.

**If it fails.**

- `PERMISSION_DENIED` reading the notebook: share the folder with the service principal (point 2).
- `PERMISSION_DENIED` on a table: check `SHOW GRANTS` from L0 step 10.
- Cannot select the service principal in **Run as**: you lack **Service Principal: User** (point 3).

### Step 10. Record results and open the pull request

**Do it.** Send me your numbers (row counts, the reconcile results, the best and worst carrier, any errors). I record them here. Then:

```bash
git switch level/01-batch-medallion
git pull
git add L1-batch-medallion/README.md README.md
git commit -m "docs: record L1 results"
git push
```

Open a pull request into `main`, add a description, **Squash and merge**, and clean up as in L0 step 12.

## Production notes

- **Bronze never rejects data.** All strings, load metadata, schema evolution on. Rejecting happens in silver, where rules are explicit.
- **Every step is idempotent**, so retries and reruns are safe: `COPY INTO` skips loaded files, `MERGE` only updates newer rows, `INSERT OVERWRITE` replaces atomically.
- **Constraints are cheap insurance.** A failed load is better than silently wrong data, and atomicity guarantees nothing is half-written.
- **Reconcile counts at every layer** and keep the numbers in the README.
- **Full-bronze `MERGE` does not scale.** Fine for months of data, too slow for years. Change Data Feed (L2) or streaming (L4, L5) fix that.
- **`VACUUM` and time travel are a trade-off.** Longer retention means more storage cost but a longer undo window. Managed tables with predictive optimization run `VACUUM` and `OPTIMIZE` for you.

## Cleanup and cost

- S3 keeps the two CSV files (about 500 MB) and the Delta files for bronze, silver and gold. A few cents a month.
- The job has no trigger, so it costs nothing until you run it.
- Keep everything; L2 and L3 build on these tables.

## Self-check questions

<details>
<summary>1. Why does bronze store every column as a string?</summary>

So bronze never rejects source data. If the source changes a format, the load still succeeds, and the problem shows up in silver, where conversion rules are explicit and visible. You can always re-derive silver from bronze.
</details>

<details>
<summary>2. You run the bronze notebook twice. Why is there no duplicate data?</summary>

`COPY INTO` keeps track of which files it has loaded and skips them. It is idempotent at file level.
</details>

<details>
<summary>3. An INSERT with 1,000 good rows and 1 row that breaks a CHECK constraint: how many rows are written?</summary>

Zero. The write is one transaction; the constraint violation aborts it, and no commit is written to the log. That is atomicity plus consistency.
</details>

<details>
<summary>4. Why must the MERGE source be deduplicated on the join key?</summary>

If two source rows match the same target row, `MERGE` cannot know which one should win, so Delta fails the statement instead of choosing at random. You decide the rule explicitly, here "latest ingested wins".
</details>

<details>
<summary>5. After a DELETE, how can the data still be read with VERSION AS OF?</summary>

`DELETE` writes a new version that no longer references the old data files, but it does not delete them. Time travel reads the older version, whose files still exist until `VACUUM` removes them after the retention period.
</details>

<details>
<summary>6. Why INSERT OVERWRITE for gold instead of DELETE then INSERT?</summary>

`INSERT OVERWRITE` is one atomic commit: readers see the old or the new content, never an empty table in between. `DELETE` followed by `INSERT` is two commits, and a reader between them sees nothing.
</details>

## Next level

L2: Operational database and CDC. A Postgres booking system produces inserts, updates and deletes. You capture those changes into the lakehouse, apply them with SCD Type 1, then keep full history with SCD Type 2, and use Change Data Feed to make the silver `MERGE` from this level incremental.

## References

- [BTS Airline On-Time Performance tables](https://www.transtats.bts.gov/Tables.asp?QO_VQ=EFD)
- [COPY INTO examples](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/examples)
- [Databricks CLI tutorial](https://docs.databricks.com/aws/en/dev-tools/cli/tutorial)
