![Awesome Financial Data Pipeline (ETL) Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Data-Pipeline-ETL/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Financial-Data-Pipeline-ETL/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Financial-Data-Pipeline-ETL?style=flat-square" alt="Last Commit" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💰 Awesome Financial Data Pipeline (ETL / ELT)

> **Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
> *Focused on Financial & Payment ELT/ETL Connectors, Real-Time Ledger Change Data Capture (CDC), SQL Financial Transformations & Metric Rollups, Data Quality & Reconciliation Testing, Workflow Orchestration & Open-Banking Sync*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Financial Data Pipelines (ETL/ELT)**. These ingestion engines, CDC connectors, transformation frameworks, and orchestrators extract raw payment, billing, accounting, and banking records (**Stripe, Xero, QuickBooks, NetSuite, SAP, Razorpay, Adyen, PostgreSQL ledgers**)—normalizing multi-currency transactions, handling schema drift, enforcing automated reconciliation checks, and loading audit-ready financial data into cloud data warehouses and lakehouses.

- **☁️ SaaS & Commercial Leaders:** Stripe Data Pipeline, Fivetran, Stitch (Qlik Talend), Matillion, Airbyte Cloud, Rivery (Boomi), Hevo Data, Estuary Flow, Meltano Cloud, and Weld.
- **🛠️ Open-Source Ecosystem:** Flagship ELT & financial API connectors (`Airbyte`, `dlt`, `Meltano`, `CloudQuery`), real-time CDC & streaming engines (`Kafka`, `Flink`, `Debezium`, `PeerDB`, `RisingWave`, `Apache SeaTunnel`, `Redpanda Connect`), workflow orchestrators (`n8n`, `Apache Airflow`, `Kestra`, `Dagster`, `Mage`), SQL transformation & reconciliation suites (`dbt Core`, `DuckDB`, `ClickHouse`, `Trino`, `Great Expectations`, `Soda Core`), and lakehouse/governance layers (`Apache Iceberg`, `OpenMetadata`, `DataHub`, `OpenLineage`, `Bruin`).

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Integration** market is estimated at **$14.3B–$21.5B in 2026** (with the core **ETL & Data Pipeline** segment valued at **$7.6B–$10.2B**, growing at **11%–15% CAGR**) driven by real-time AI readiness, cloud warehouse adoption, and automated financial compliance. Structurally, the sector is **consolidated at the enterprise/legacy top** (anchored by hyperscalers and incumbents like Informatica, IBM, SAP, and Qlik/Talend) yet **heavily fragmented at the modern cloud-native and open-source layer**, where specialized ELT, CDC, streaming, and reverse-ETL tools compete vigorously rather than operating as a winner-take-all market.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable workflow automation engine ideal for lightweight financial ETL—syncing Stripe/Razorpay webhooks, bank CSV/OFX statements, and Slack anomaly alerts into PostgreSQL or ERPNext.

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Ultra-fast open-source columnar OLAP database storing billions of payment, ledger, and clickstream events with materialized views for real-time financial aggregations.

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Ubiquitous open-source workflow orchestration platform scheduling complex, dependency-driven daily financial ETL jobs, end-of-month close pipelines, and regulatory batch transfers.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Blazing-fast open-source in-process analytical SQL database powering lightweight financial ETL, Parquet/CSV/JSON bank-statement ingestion, and local `dbt-duckdb` transformations.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Distributed event-streaming backbone powering high-throughput, fault-tolerant payment event ingestion, real-time fraud scoring, and immutable financial ledger logs.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Declarative, event-driven open-source orchestration platform using YAML workflows and a rich web UI to coordinate API extractions, SQL transformations, Python scripts, and SFTP bank file transfers.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Stateful stream-processing framework built for exactly-once financial aggregations, real-time payment reconciliation, and low-latency risk/fraud pipelines.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Flagship open-source ELT data integration platform offering 350+ containerized connectors (Stripe, Xero, QuickBooks, NetSuite, Chargebee, Recurly, Postgres, MySQL), a low-code YAML/UI Connector Builder, and Python/Java CDKs.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub_Stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Modern, asset-centric open-source data orchestrator built in Python ideal for financial pipelines—providing software-defined data assets, partitioning, data lineage, and native `Airbyte`/`dlt`/`dbt` integration.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata, data discovery, data quality, and governance platform tracking end-to-end lineage across financial warehouses, dbt models, and BI dashboards.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source SQL transformation framework codifying GAAP/IFRS revenue recognition (`ASC 606`), multi-currency FX conversions, Stripe/bank payout reconciliations, and SaaS ARR/MRR rollups in Git.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine enabling federated queries across PostgreSQL ledgers, Apache Iceberg lakes, Kafka topics, and S3 Parquet files without moving data.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Standard open-source distributed Change Data Capture (CDC) platform tailing transaction logs from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB to stream real-time ledger mutations with zero missed rows.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible open-source metadata platform providing real-time data lineage, PII/PCI governance, and impact analysis for regulated financial data stacks.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub_Stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Leading open-source data quality framework enforcing automated financial integrity gates (`SUM(debits) == SUM(credits)`, non-null currency codes, zero duplicate `transaction_id`s) before data reaches executive reports.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration engine engineered for massive-scale batch and real-time CDC synchronization across 100+ databases, lakes, and warehouses.

- **[Apache Iceberg (`apache/iceberg`)](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open-source ACID lakehouse table format enabling time-travel auditing, partition evolution, and multi-engine querying across financial data lakes.

- **[RisingWave (`risingwavelabs/risingwave`)](https://github.com/risingwavelabs/risingwave)** [![GitHub_Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  PostgreSQL-compatible distributed SQL streaming database computing real-time materialized views over Kafka/CDC payment streams.

- **[Mage (`mage-ai/mage-ai`)](https://github.com/mage-ai/mage-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers)  
  Developer-friendly open-source hybrid data pipeline tool combining interactive notebook-style Python/SQL blocks with production scheduling, streaming support, and built-in data validation tests.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Fast, single-binary open-source stream processor written in Go (formerly Benthos) with stateless Bloblang mappings bridging payment webhooks, Kafka/NATS streams, S3 Parquet files, and SQL databases.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com/cloudquery/cloudquery)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework written in Go extracting billing, cloud cost (`AWS Cost Explorer`, `GCP`, `Azure`), Stripe, and SaaS API records into PostgreSQL, ClickHouse, and Parquet.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight, Python-first open-source ELT library featuring verified financial sources (Stripe, Xero, QuickBooks, Shopify, HubSpot, SQL databases), automatic schema evolution, incremental state cursors, and DuckDB/Postgres/Snowflake destinations.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com/PeerDB-io/peerdb)** [![GitHub_Stars](https://img.shields.io/github/stars/PeerDB-io/peerdb?style=social&color=white)](https://github.com/PeerDB-io/peerdb/stargazers)  
  Ultra-fast, PostgreSQL-native open-source CDC and data-movement engine written in Go streaming high-volume financial ledger tables into ClickHouse, Snowflake, BigQuery, Kafka, and S3.

- **[OpenLineage (`OpenLineage/OpenLineage`)](https://github.com/OpenLineage/OpenLineage)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard for metadata and lineage collection across Airflow, Spark, dbt, and Flink, providing audit-ready provenance for financial reporting.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Declarative, Git-native open-source DataOps CLI orchestrating 600+ Singer extractors (`taps`) and loaders (`targets`) alongside `dbt` transformations with `meltano.yml` version control.

- **[Soda Core (`sodadata/soda-core`)](https://github.com/sodadata/soda-core)** [![GitHub_Stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source CLI and Python library using human-readable SodaCL checks to detect financial schema drift, null amounts, and reconciliation anomalies in CI/CD.

- **[Bruin (`bruin-data/bruin`)](https://github.com/bruin-data/bruin)** [![GitHub_Stars](https://img.shields.io/github/stars/bruin-data/bruin?style=social&color=white)](https://github.com/bruin-data/bruin/stargazers)  
  All-in-one open-source CLI data pipeline tool combining `ingestr` connectors, SQL/Python transformations, and built-in data quality checks in a single Git-native workflow.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms or open-source financial ETL projects. Please keep descriptions factual, include official links, and verify pricing or repository details.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Financial-Data-Pipeline-ETL&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Financial-Data-Pipeline-ETL&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Financial Data Pipeline (ETL)**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own financial data stack reference
- 📢 **Share** it with fellow data engineers, FinTech architects, and analytics teams
- ☕ **Buy me a coffee / Sponsor** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

Pricing, free tier limits, company valuations/revenues, and GitHub Stars_Counts are point-in-time snapshots (December 2026) and may change. Always verify current terms on each vendor's official pricing page or repository.
