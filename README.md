# DBX Airlines Use Case

An end-to-end data engineering project on airline data, built one level at a time on Databricks and AWS, then ported to Azure. Each level lives in its own folder with a step-by-step guide.

## Goal

Build the data platform a small airline analytics team would run:

- **Batch:** monthly US flight on-time performance files.
- **Operational database:** a Postgres booking system (passengers, bookings, fares) whose changes flow into the lakehouse.
- **Streaming:** live aircraft positions from a public API, through Confluent Kafka.
- **Event triggers:** jobs that start when data arrives, not only on a schedule.
- **Analytics:** a star schema for delays, routes and revenue, built with dbt.
- **Production habits:** optimization, CI/CD, governance and monitoring.
- **Final target, a metadata-driven framework:** onboarding a new upstream table should need only data discovery and a config entry, not a new pipeline written by hand.

## Platforms and access

| Tool | Edition and access | Used in |
| --- | --- | --- |
| Databricks on AWS | Enterprise, account admin | Every level |
| AWS | Account admin | Storage (S3), IAM, Lambda, Postgres |
| GitHub | Free, public repository | Every level, CI/CD in L8 |
| Confluent Cloud | Admin for topics, service accounts and Schema Registry. No new clusters or compute pools. | L4 |
| Airflow | Optional | L8 extras |
| Terraform | Optional | L0 notes, L8 extras |
| Azure | Free account | L10 |

## Learning path

Follow the levels in order. Each builds on objects from the earlier ones. Advanced topics such as SCD Type 2 and the star schema only come after the basics they depend on.

**Regular way first, framework last.** L1 to L9 build each pipeline by hand on purpose. You feel the repetition (same ingestion code, same SCD logic, same job definition for every table), and you learn exactly what each piece does. L11 then pulls those repeated parts into reusable templates driven by config. You can only design a good framework once you know which parts change per table and which stay the same.

| Level | Topic | What you learn | Status | Link |
| --- | --- | --- | --- | --- |
| L0 | Foundations and setup | GitHub repo and branch rules, S3 layout, read/write storage credential, dedicated catalog and schemas, service principal, Databricks CLI | Completed | [L0-setup](L0-setup/README.md) |
| L1 | Batch medallion on flight data | BTS on-time data into bronze, silver, gold. Delta Lake ACID: transaction log, time travel, `MERGE`, constraints, concurrent writes | In progress | [L1-batch-medallion](L1-batch-medallion/README.md) |
| L2 | Operational database and CDC | Postgres booking system, ingestion from a database, Change Data Feed, SCD Type 1, then SCD Type 2 | Not started | L2-postgres-cdc-scd |
| L3 | Event-driven triggers | File arrival and table update triggers, then S3 event to AWS Lambda to a Lakeflow job | Not started | L3-triggers |
| L4 | Streaming and APIs | Public flight API, Python producer, Confluent topic with Schema Registry, Structured Streaming into Delta, watermarks | Not started | L4-streaming-confluent |
| L5 | Spark Declarative Pipelines (SDP) | Rebuild L1 to L4 declaratively: streaming tables, materialized views, expectations, `AUTO CDC` for SCD | Not started | L5-sdp |
| L6 | Star schema with dbt | Kimball modeling, fact and dimension tables, surrogate keys, SCD2 dimensions with dbt snapshots, dbt tests and docs | Not started | L6-star-schema-dbt |
| L7 | Optimization | File sizing, partitioning vs liquid clustering, data skew, salting, AQE, broadcast joins, Photon, reading the Spark UI | Not started | L7-optimization |
| L8 | CI/CD and orchestration | Declarative Automation Bundles, GitHub Actions to dev and prod, Lakeflow Jobs. Extras: Airflow, Terraform | Not started | L8-cicd |
| L9 | Governance and operations | Grants, row filters and column masks, lineage, secrets, system tables for cost and monitoring, unit tests | Not started | L9-governance-ops |
| L10 | Port to Azure | ADLS Gen2, access connectors, Event Grid to Azure Functions, Event Hubs, what changes and what stays | Not started | L10-azure |
| L11 | Metadata-driven ingestion framework (final target) | Turn the hand-built pipelines into a framework: data discovery, then a new source or table is added only as YAML or JSON config. Declarative Automation Bundles deploy it and pipelines are generated automatically. Config schema and validation, generic bronze and silver templates, SCD and CDC options per table, quality rules from config, testing the framework | Not started | L11-ingestion-framework |

## Data sources

All sources are free and public.

| Source | What it gives | Level |
| --- | --- | --- |
| [BTS Airline On-Time Performance](https://www.transtats.bts.gov/Tables.asp?QO_VQ=EFD) (US Department of Transportation) | One row per US domestic flight: carrier, origin, destination, scheduled and actual times, delays and their causes, cancellations. About 500,000 rows a month. | L1 |
| BTS lookup tables (airports, carriers) | Codes to names, for dimensions | L1, L6 |
| Synthetic booking system | Passengers, bookings and fares generated with Python, using real airports and carriers from BTS. Lets us create updates and deletes for CDC on purpose. | L2 |
| OpenSky Network REST API | Live aircraft positions (state vectors), free with an account | L4 |

## Overall architecture

```mermaid
flowchart LR
  subgraph Sources
    BTS["BTS on-time CSV files"]
    PG["Postgres booking DB"]
    API["OpenSky API"]
  end
  subgraph AWS
    S3["S3 landing"]
    LMB["Lambda"]
  end
  subgraph Confluent
    TOPIC["Kafka topic + Schema Registry"]
  end
  subgraph DBX["Databricks / Unity Catalog: catalog airlines"]
    BR["bronze"]
    SI["silver (SCD1, SCD2)"]
    GO["gold star schema (dbt)"]
    JOB["Lakeflow jobs and SDP pipelines"]
  end
  GH["GitHub Actions + Bundles"]
  BTS --> S3 --> BR
  S3 -. "event" .-> LMB -. "run job" .-> JOB
  PG -->|"CDC"| BR
  API -->|"producer"| TOPIC -->|"stream"| BR
  BR --> SI --> GO
  JOB --- BR
  GH -->|"deploy"| JOB
```

## Naming conventions

### Hyphen or underscore?

One rule: **underscore `_` for anything you reference in code, hyphen `-` for cloud and infrastructure names.** Always lowercase.

| Use `_` underscore | Use `-` hyphen |
| --- | --- |
| Catalogs, schemas, tables, views, columns | S3 buckets and folders |
| Volumes | IAM roles and policies |
| Storage credentials, external locations | Lambda functions and other AWS resources |
| Python files, functions, variables | Kafka topics |
| dbt models, seeds, sources | Service principals |
| YAML or JSON config keys, bundle resource keys | Git branches |

**Why.** In SQL and Python a hyphen is the minus sign: `airlines.silver.flight-delays` means "flight minus delays" unless you wrap it in backticks every time. So code-facing names use underscores. Cloud services often reject underscores (S3 bucket names cannot contain them) or follow hyphen conventions, and hyphens read better in URLs and ARNs. Lowercase avoids case-sensitivity surprises across systems.

**Exception.** The repository name `DBX_Airlines_Use_Case` stays as it is.

### Patterns

| Object | Pattern | Example |
| --- | --- | --- |
| AWS resources | `dbx-airlines-<purpose>` | `dbx-airlines-uc-role` |
| S3 paths | `s3://de-use-cases/dbx-airlines/<area>/` | `s3://de-use-cases/dbx-airlines/landing/` |
| Unity Catalog objects | `airlines_<purpose>` for credentials and locations | `airlines_landing_location` |
| Tables | `airlines.<layer>.<entity>` | `airlines.silver.flights` |
| Git branches | `level/<nn>-<topic>` or `docs/<topic>` | `level/01-batch-medallion` |

## Concept map: AWS and Azure

We build on AWS first. This table is the cheat sheet for L10.

| Idea | AWS | Azure |
| --- | --- | --- |
| Object storage | S3 | ADLS Gen2 |
| Identity Databricks uses for storage | IAM role | Access connector (managed identity) |
| Run code when a file lands | S3 event to Lambda | Event Grid to Azure Functions |
| Low-code orchestration | Step Functions, MWAA | Azure Data Factory |
| Managed Postgres | RDS for PostgreSQL | Azure Database for PostgreSQL |
| Kafka-compatible stream | Confluent, MSK | Confluent, Event Hubs |
| Secrets | Secrets Manager | Key Vault |

## How each level works

- Each level README has a TL;DR, a flow diagram, key concepts, objects created, and numbered steps. Each step has **Goal**, **Why**, **Do it**, **Verify** and **If it fails**.
- We do one step at a time. After you finish a step, tell me what happened, including errors, and I update the README with what really happened.
- Each level ends with production notes, cleanup and cost, and self-check questions.
- One branch and one pull request per level.

## Documentation policy

Record a step as completed only after the owner has executed it and confirmed it finished without issues. Recommendations are not completed work.

Explain each newly introduced command before asking the owner to execute it: its purpose, each option and argument, the effect of leaving an option out, and the expected result, in beginner-friendly language.

Each level README includes a Mermaid flow diagram near the top, which GitHub renders as a picture.
