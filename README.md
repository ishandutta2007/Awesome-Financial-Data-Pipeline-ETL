# Awesome-Financial-Data-Pipeline-ETL

## Top Financial Data Pipeline (ETL) Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Financial & Payment ELT/ETL Connectors, Real-Time Ledger Change Data Capture (CDC), SQL Financial Transformations & Metric Rollups, Data Quality & Reconciliation Testing, Workflow Orchestration & Open-Banking Sync*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Data Pipelines (ETL/ELT)**. These ingestion engines, CDC connectors, transformation frameworks, and orchestrators extract raw payment, billing, accounting, and banking records (Stripe, Xero, QuickBooks, NetSuite, SAP, Razorpay, Adyen, PostgreSQL ledgers)—normalizing multi-currency transactions, handling schema drift, enforcing automated reconciliation checks, and loading audit-ready financial data into warehouses and lakehouses.



**Examples** include Stripe Data Pipeline, Fivetran, Airbyte Cloud, Stitch (Qlik Talend), Rivery (Boomi), Matillion Data Productivity Cloud, Meltano Cloud (Arch), Weld, Estuary Flow, and Hevo Data (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship open-source ELT & financial API connectors (Airbyte, dlt, Meltano, Singer Taps/Targets, CloudQuery), real-time CDC & high-scale ingestion engines (Debezium, PeerDB, Apache SeaTunnel, Redpanda Connect), workflow orchestrators (Dagster, Apache Airflow, Kestra, Mage), and SQL financial transformation & reconciliation quality suites (dbt Core, Great Expectations, Soda Core, DuckDB) — ideal for financial data engineers, FinTech architects, analytics engineers, and FP&A data teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Data Pipeline](https://stripe.com)** | Managed zero-ETL financial data sync streaming Stripe payments, payouts, subscriptions, invoices, and balance transactions into Snowflake, Redshift, BigQuery, Databricks, and Postgres. | ~$109/mo (warehouse sync, up to 1,000 charges) or $0.0045/row (Postgres) | 30-day free trial (warehouse sync); 5,000 rows/mo free forever (Postgres sync) | $159B valuation (Feb 2026); ~$6.8B est. annual net revenue |
| **[Fivetran](https://fivetran.com)** | Zero-maintenance automated ELT platform offering 500+ pre-built connectors for Stripe, NetSuite, SAP, QuickBooks, Xero, Salesforce, and banking/ERP databases with automatic schema migrations. | $5/mo minimum per paid connection; ~$495 per 1M MAR (Standard) | Free forever up to 500,000 MAR/mo, 3,500 Activations MAR/mo, and 5,000 MMR/mo | $5.6B valuation (Series D); ~$600M combined ARR (post-dbt Labs merger) |
| **[Stitch (by Qlik Talend)](https://stitchdata.com)** | Cloud-first, developer-friendly ETL service built on the open-source Singer specification rapidly replicating SaaS billing, CRM, and database records into cloud data warehouses. | $100/mo (Standard, 5M rows/mo, 1 destination, up to 10 sources) | 14-day free trial with unlimited rows and all integrations (no card required) | Parent Qlik ($3B) & Talend ($2.4B) merged; >$200M combined Cloud ARR |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native data integration and transformation platform featuring visual ELT pipelines, pushdown SQL execution on Snowflake/Databricks/BigQuery, and AI-assisted pipeline building. | ~$1,000/mo (~$2.00–$3.50/credit; 1–3 credits/task hr) | 14-day free trial with 500 free credits | $1.5B valuation (Series E); $90.1M annual revenue (FY2026) |
| **[Airbyte Cloud](https://airbyte.com)** | Managed cloud ELT service built on the open-source Airbyte catalog featuring 350+ connectors, an AI-assisted low-code Connector Builder, and automated incremental syncs into warehouses and Iceberg lakes. | $20/mo (Standard, includes 5 base credits; $5 per extra credit) | 14-day free trial with 400 trial credits (~100 GB syncs, no card required) | $1.5B valuation (Series B); ~$10M–$20M est. ARR |
| **[Rivery (by Boomi)](https://rivery.io)** | Cloud SaaS ELT and data orchestration platform combining pre-built financial/marketing connectors, Python/SQL transformations, and multi-environment CI/CD workflows. | $0.90 per BDU credit (Pay-As-You-Go; ~1 credit/100 MB or ~0.5/API run) | 14-day free trial or up to 1,000 free credits (~$1,200 value) | Parent Boomi ~$1B ARR; Rivery standalone ~$15M–$21M est. revenue |
| **[Hevo Data](https://hevodata.com)** | No-code, automated real-time ELT data pipeline platform offering 150+ pre-built connectors for payment gateways, ERPs, databases, and SaaS applications with automated schema mapping. | $265/mo billed annually ($299/mo monthly) for up to 5M events/mo | Free forever up to 1M events/mo (limited sources, 1-hr sync); 14-day trial on paid tiers | $100M–$500M est. valuation; ~$45M–$80M est. ARR ($44.5M raised) |
| **[Estuary Flow](https://estuary.dev)** | Real-time DataOps and streaming CDC/ETL platform unifying sub-second database replication, SaaS connectors, and continuous stateful transformations into warehouses and Kafka. | $0.50/GB moved + $100/mo per connector instance (first 6) | Free forever (Developer): up to 10 GB/mo and 2 connector instances | $68M–$250M est. valuation; ~$1.6M–$3.4M est. ARR ($24M raised) |
| **[Meltano (Arch Cloud & Enterprise)](https://meltano.com)** | Git-native DataOps and ELT platform built around Singer connectors and `dbt` enabling engineering teams to version-control, test, and deploy financial data pipelines via CI/CD. | £12,000/yr (Starter, 200 compute hrs/mo); self-hosted Core is $0 | 30-day free trial with 100 compute hours (no card required); Core is MIT open-source | $12.4M total funding; ~$1M–$10M est. revenue |
| **[Weld](https://weld.app)** | All-in-one cloud ELT and reverse-ETL platform uniting SaaS/accounting data connectors, SQL modeling, and operational metric syncs back into CRMs and financial tools. | $99/mo billed annually (Basic: 1 user, 2 connectors, daily syncs) | 14-day free trial on all standard plans (Basic, Premium, Business) | $6.94M total funding; ~$500K–$1M est. revenue |



## Open-Source GitHub Projects



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Flagship open-source ELT data integration platform offering 350+ containerized connectors (Stripe, Xero, QuickBooks, NetSuite, Chargebee, Recurly, Postgres, MySQL), a low-code YAML/UI Connector Builder, and Python/Java CDKs.



- **[dlt (`dlt-hub/dlt` - data load tool)](https://github.com)**  

  Lightweight, Python-first open-source ELT library featuring verified financial sources (Stripe, Xero, QuickBooks, Shopify, HubSpot, SQL databases), automatic schema evolution, incremental state cursors, and DuckDB/Postgres/Snowflake destinations.



- **[Meltano (`meltano/meltano`) & Singer SDK (`meltano/sdk`)](https://github.com)**  

  Declarative, Git-native open-source DataOps CLI orchestrating 600+ Singer extractors (`taps`) and loaders (`targets`) alongside `dbt` transformations with `meltano.yml` version control.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source SQL transformation framework codifying GAAP/IFRS revenue recognition (`ASC 606`), multi-currency FX conversions, Stripe/bank payout reconciliations, and SaaS ARR/MRR rollups in Git.



- **[Dagster (`dagster-io/dagster`)](https://github.com)**  

  Modern, asset-centric open-source data orchestrator built in Python ideal for financial pipelines—providing software-defined data assets, partitioning, data lineage, and native `Airbyte`/`dlt`/`dbt` integration.



- **[Apache Airflow (`apache/airflow`)](https://github.com)**  

  Ubiquitous open-source workflow orchestration platform scheduling complex, dependency-driven daily financial ETL jobs, end-of-month close pipelines, and regulatory batch transfers.



- **[Kestra (`kestra-io/kestra`)](https://github.com)**  

  Declarative, event-driven open-source orchestration platform using YAML workflows and a rich web UI to coordinate API extractions, SQL transformations, Python scripts, and SFTP bank file transfers.



- **[Mage (`mage-ai/mage-ai`)](https://github.com)**  

  Developer-friendly open-source hybrid data pipeline tool combining interactive notebook-style Python/SQL blocks with production scheduling, streaming support, and built-in data validation tests.



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Standard open-source distributed Change Data Capture (CDC) platform tailing transaction logs from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB to stream real-time ledger mutations with zero missed rows.



- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com)**  

  Ultra-fast, PostgreSQL-native open-source CDC and data-movement engine written in Go streaming high-volume financial ledger tables into ClickHouse, Snowflake, BigQuery, Kafka, and S3.



- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com)**  

  High-performance, distributed open-source data integration engine engineered for massive-scale batch and real-time CDC synchronization across 100+ databases, lakes, and warehouses.



- **[Redpanda Connect (formerly Benthos `redpanda-data/connect`)](https://github.com)**  

  Fast, single-binary open-source stream processor written in Go with stateless Bloblang mappings bridging payment webhooks, Kafka/NATS streams, S3 Parquet files, and SQL databases.



- **[Great Expectations (`great-expectations/great_expectations`) & Soda Core (`sodadata/soda-core`)](https://github.com)**  

  Leading open-source data quality frameworks enforcing automated financial integrity gates (`SUM(debits) == SUM(credits)`, non-null currency codes, zero duplicate `transaction_id`s) before data reaches executive reports.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast open-source in-process analytical SQL database powering lightweight financial ETL, Parquet/CSV/JSON bank-statement ingestion, and local `dbt-duckdb` transformations.



- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)**  

  Ultra-fast open-source columnar OLAP database storing billions of payment, ledger, and clickstream events with materialized views for real-time financial aggregations.



- **[Apache Iceberg (`apache/iceberg`) & Apache Polaris (`apache/polaris`)](https://github.com)**  

  Open-source ACID lakehouse table format and vendor-neutral REST catalog enabling time-travel auditing, partition evolution, and multi-engine querying across financial data lakes.



- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  

  High-performance open-source ELT framework written in Go extracting billing, cloud cost (`AWS Cost Explorer`, `GCP`, `Azure`), Stripe, and SaaS API records into PostgreSQL, ClickHouse, and Parquet.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation engine ideal for lightweight financial ETL—syncing Stripe/Razorpay webhooks, bank CSV/OFX statements, and Slack anomaly alerts into PostgreSQL or ERPNext.



- **[OpenMetadata (`open-metadata/OpenMetadata`) & OpenLineage (`OpenLineage/OpenLineage`)](https://github.com)**
