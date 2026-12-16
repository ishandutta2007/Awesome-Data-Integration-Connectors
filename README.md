# Awesome-Data-Integration-Connectors

## Top Data Integration & Connectors Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on ELT / ETL Pipelines, Change Data Capture (CDC), SaaS & ERP API Connectors, Streaming Data Integration & Custom Connector SDKs*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Integration & Connectors**. These tools extract, normalize, stream, and load data across hundreds of SaaS APIs, relational databases, ERPs, HRIS/payroll systems, and cloud object stores into analytical warehouses and lakehouses with automated schema evolution and incremental state tracking.



**Examples** include Deel Data Connectors, Fivetran, Airbyte Cloud, Stitch (Qlik), Rivery (Boomi), Matillion, Hevo Data, Portable, Estuary Flow, and Talend (Qlik) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source ELT & connector platforms (`Airbyte`, `Meltano`, `dlt`, `Apache SeaTunnel`, `CloudQuery`), real-time Change Data Capture (`Debezium`, `PeerDB`, `Pg_ivm / Maxwell`), streaming & visual ETL pipelines (`Apache NiFi`, `Apache Hop`, `Redpanda Connect`, `StreamSets`), and low-code Connector Development Kits (`Singer SDK`, `Airbyte CDK`) — ideal for data engineers, analytics engineers, and platform teams building sovereign data integration stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Deel Data Connectors & API Integrations](https://deel.com)** | Global HR and payroll data integration ecosystem syncing employee, contractor, time-off, and compensation records across 100+ accounting, ERP, ATS, and BI platforms. | **$49/month** (Contractor Management; API bundled; Core HR $5/employee/mo above 200) | **Free forever** for Core HRIS up to **200 employees** (includes API access with org-wide rate limits) | **$17.3B valuation** (~$1.3B–$1.5B ARR) |
| **[Stitch (by Qlik)](https://stitchdata.com)** | Developer-friendly cloud ETL service built on the open-source Singer specification for rapidly replicating SaaS and database sources into cloud warehouses. | **$100/month** (Standard Plan, up to 5M rows/mo, 1 destination, 10 sources, 5 users) | **14-day free trial** with **unlimited row syncing** across all integrations (no permanent free tier) | **~$10B valuation** (Qlik; ~$650M–$750M+ revenue) |
| **[Talend Cloud (by Qlik)](https://talend.com)** | Enterprise data integration, quality, and API governance suite supporting hybrid cloud, big data, and legacy ERP/mainframe connectivity. | **Starter Edition** (Qlik Talend Cloud capacity subscription, 25GB baseline; quote-based) | **14-day free trial** of Qlik Talend Cloud (no credit card required; no permanent free tier) | **~$10B valuation** (Qlik; ~$650M–$750M+ revenue) |
| **[Fivetran](https://fivetran.com)** | Managed ELT data movement leader offering 500+ automated, zero-maintenance connectors syncing SaaS apps, ERPs, and databases into cloud data warehouses and lakehouses. | **Standard Plan** (consumption-based per-connection MAR pricing; free up to 500k MAR) | **Free forever** up to **500,000 MAR/month** (connections), **3,500 MAR/month** (activations), **5,000 MMR/month**; plus **14-day free trial** | **~$5.8B valuation** (~$300M+ standalone / ~$600M post-dbt merger ARR) |
| **[Rivery (Acquired by Boomi)](https://rivery.io)** | Cloud SaaS ELT and workflow orchestration platform offering 200+ managed API connectors, custom Python/SQL logic steps, and automated data warehouse loading. | **$0.90 per BDU** (Boomi Data Unit / Rivery Credit, Pay-As-You-Go) | **14-day free trial** or **1,000 free usage credits** (~$1,200 value), whichever comes first | **~$4B valuation** (Boomi 2021 buyout; ~$1B ARR) |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native data integration and transformation platform combining visual ETL/ELT pipelines, SaaS connectors, and pushdown SQL/AI orchestration for Snowflake, Databricks, and BigQuery. | **~$2.00–$3.50 per credit** (Developer Tier pay-as-you-go, 1 developer user) | **14-day free trial** with **500 free usage credits** (no permanent free tier) | **$1.5B valuation** (~$90.1M revenue) |
| **[Airbyte Cloud](https://airbyte.com)** | Hosted edition of the open-source ELT platform featuring 400+ pre-built connectors, AI-assisted Connector Builder, Change Data Capture (CDC), and flat-rate capacity pricing. | **$10–$20/month** (Standard Plan base + volume-based credits) | **14-day free trial** with **400 free credits** (~100 GB of syncs; no permanent cloud free tier) | **$1.5B valuation** (~$18M–$20M ARR) |
| **[Hevo Data](https://hevodata.com)** | No-code automated data pipeline platform providing 150+ plug-and-play connectors, real-time CDC streaming, schema drift handling, and in-flight Python transformations. | **$265/month** billed annually ($299/mo monthly, Starter Tier up to 5M events) | **Free forever** up to **1M events/month**, **5 users**, restricted free sources, 1-hour sync; plus **14-day free trial** | **~$500M est. valuation** (~$46M–$83M est. ARR) |
| **[Estuary Flow](https://estuary.dev)** | Real-time DataOps and streaming ELT platform uniting sub-second CDC database replication, SaaS API connectors, and cloud warehouse materialization. | **$0.50/GB** + connector task hours (Cloud pay-as-you-go above free tier) | **Free forever** (Developer Plan) up to **10 GB/month** and **2 connector instances**; plus **30-day free trial** when exceeded | **~$100M–$250M est. valuation** ($24M raised) |
| **[Portable](https://portable.io)** | Long-tail cloud ELT connector specialist building and maintaining on-demand, hard-to-find SaaS API connectors for analytics teams. | **$500/month** (Basic Tier, unlimited data volume, per-flow pricing) | **14-day free trial** to test platform and connectors (no permanent free tier) | **$3.24M total funding** (early-stage private) |



## Open-Source GitHub Projects



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  The largest open-source data integration platform featuring 350+ community and certified connectors, Docker/Kubernetes execution, CDC replication, and a low-code Connector Builder.



- **[dlt (data load tool)](https://github.com)**  

  Pythonic, lightweight open-source data ingestion library embedding directly into Python scripts, Airflow, or Dagster with automatic schema inference, normalization, and incremental state.



- **[Meltano](https://github.com)**  

  GitOps-native open-source ELT and data pipeline hub orchestrating hundreds of Singer taps/targets, dbt transformations, and Great Expectations validations in version control.



- **[Debezium](https://github.com)**  

  Distributed open-source Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and lakehouses.



- **[Apache SeaTunnel](https://github.com)**  

  High-performance, distributed open-source data integration engine supporting batch and streaming synchronization across 100+ databases, message queues, and lakehouse formats.



- **[Apache NiFi](https://github.com)**  

  Enterprise-grade visual dataflow and integration platform automating high-throughput routing, transformation, protocol mediation, and backpressure across edge and cloud systems.



- **[Apache Hop](https://github.com)**  

  Metadata-driven, visual open-source data orchestration and ETL platform (successor to Pentaho Kettle) featuring hundreds of input/transform/output plugins.



- **[CloudQuery](https://github.com)**  

  High-performance open-source ELT framework written in Go using Apache Arrow to sync cloud infrastructure APIs (AWS, GCP, Azure, Kubernetes, SaaS) into SQL databases and data lakes.



- **[Redpanda Connect (formerly Benthos)](https://github.com)**  

  Declarative, stateless stream processor written in Go with Bloblang mapping for connecting, enriching, and routing high-volume events across Kafka, S3, HTTP APIs, and databases.



- **[PeerDB](https://github.com)**  

  Purpose-built open-source PostgreSQL-to-data-warehouse CDC replication engine delivering ultra-fast initial loads and low-latency streaming into ClickHouse, BigQuery, Snowflake, and S3.



- **[Singer SDK (Meltano)](https://github.com)**  

  Leading open-source Python framework for rapidly building standardized, production-grade REST, GraphQL, and SQL data taps and targets with built-in pagination, auth, and state handling.



- **[Apache Kafka Connect](https://github.com)**  

  Scalable, fault-tolerant streaming integration framework inside Apache Kafka connecting external databases, object stores, and message queues via pluggable source/sink connectors.



- **[Embulk](https://github.com)**  

  Open-source parallel bulk data loader designed to transfer records reliably between various databases, cloud object storages, and file formats with plugin extensibility.



- **[Maxwell's Daemon (Zendesk)](https://github.com)**  

  Lightweight open-source MySQL CDC utility reading binlogs and emitting row-level JSON changes directly to Kafka, Kinesis, RabbitMQ, or Google Pub/Sub.



- **[Logstash](https://github.com)**  

  Server-side data processing and ETL pipeline ingesting from dozens of structured and unstructured sources simultaneously, transforming events via Grok/Mutate filters, and shipping to sinks.



- **[n8n](https://github.com)**  

  Extensible workflow automation platform featuring 400+ pre-built SaaS/database nodes for low-code API webhook ingestion, polling syncs, and operational data routing.



- **[Steampipe](https://github.com)**  

  Zero-ETL open-source SQL query engine built on PostgreSQL Foreign Data Wrappers enabling live querying across 140+ cloud and SaaS APIs without pre-building ingestion tables.



### Additional Strong Open-Source Options



- **[Apache Iceberg](https://github.com)** and **[Delta Lake](https://github.com)** as open ACID lakehouse destination formats supporting schema evolution and upserts from CDC pipelines.

- **[Apache Airflow](https://github.com)** and **[Dagster](https://github.com)** for scheduling, retrying, and monitoring Airbyte, dlt, and Meltano connector sync runs.

- **[OpenLineage](https://github.com)** for capturing automated dataset and column lineage across ingestion connectors and downstream warehouse tables.

- **[DuckDB](https://github.com)** as a fast, zero-infrastructure local target for testing `dlt` and `Airbyte` connector outputs during development.

- Many community **SQLMesh / dbt Source Packages** normalizing raw Fivetran, Airbyte, and dlt landing schemas into clean analytics models.



**Frameworks for building custom systems**: Combine **Airbyte + dlt / Singer SDK** (SaaS & API ELT connectors), **Debezium / PeerDB** (real-time database CDC), **Redpanda Connect / Apache NiFi** (streaming & protocol routing), **Dagster / Airflow** (orchestration & retries), and **OpenLineage** (end-to-end lineage) for a sovereign Data Integration & Connectors stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
