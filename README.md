![Awesome Data Integration & Connectors](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Integration-Connectors/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Data-Integration-Connectors?style=flat-square&logo=github" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Data-Integration-Connectors/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data Integration & Connectors

## 🌐 Top Data Integration, ELT/ETL Pipelines & CDC Connectors Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on ELT / ETL Pipelines, Change Data Capture (CDC), SaaS & ERP API Connectors, Streaming Data Integration & Custom Connector SDKs*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Integration & Connectors**. These tools extract, normalize, stream, and load data across hundreds of SaaS APIs, relational databases, ERPs, HRIS/payroll systems, and cloud object stores into analytical warehouses and lakehouses with automated schema evolution and incremental state tracking.

**Examples** include Deel Data Connectors, Fivetran, Airbyte Cloud, Stitch (Qlik), Rivery (Boomi), Matillion, Hevo Data, Portable, Estuary Flow, and Talend (Qlik) (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source ELT & connector platforms (`Airbyte`, `Meltano`, `dlt`, `Apache SeaTunnel`, `CloudQuery`, `Sling`, `Bruin`), real-time Change Data Capture (`Debezium`, `Apache Flink CDC`, `PeerDB`, `Maxwell`), streaming & visual ETL pipelines (`Apache NiFi`, `Apache Hop`, `Redpanda Connect`, `Mage`), and low-code Connector Development Kits (`Singer SDK`, `Airbyte CDK`) — ideal for data engineers, analytics engineers, and platform teams building sovereign data integration stacks.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global data integration market is estimated at **$17.6B–$24.2B in 2025** (projected to reach **$33B–$68B by 2030–2035** at a **~10%–13.6% CAGR**), propelled by cloud warehouse migrations, real-time AI/LLM data pipelines, and multi-cloud governance. The sector is **moderately fragmented** rather than winner-take-all: while enterprise incumbents (Qlik/Talend, Fivetran, Boomi) lead managed connectors, open-source ELT frameworks (`Airbyte`, `dlt`, `Debezium`), streaming engines, and long-tail API specialists continue to capture distinct segments.

## ☁️ SaaS/Hosted Platforms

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

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub_Stars_Count descending)*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Extensible workflow automation platform featuring 400+ pre-built SaaS/database nodes for low-code API webhook ingestion, polling syncs, and operational data routing.

- **[Apache Kafka Connect (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Scalable, fault-tolerant streaming integration framework inside Apache Kafka connecting external databases, object stores, and message queues via pluggable source/sink connectors.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  The largest open-source data integration platform featuring 350+ community and certified connectors, Docker/Kubernetes execution, CDC replication, and a low-code Connector Builder.

- **[Logstash (`elastic/logstash`)](https://github.com/elastic/logstash)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/logstash?style=social&color=white)](https://github.com/elastic/logstash/stargazers)  
  Server-side data processing and ETL pipeline ingesting from dozens of structured and unstructured sources simultaneously, transforming events via Grok/Mutate filters, and shipping to sinks.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed open-source Change Data Capture (CDC) platform streaming real-time row-level database changes from PostgreSQL, MySQL, MongoDB, Oracle, and SQL Server into Kafka and lakehouses.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration engine supporting batch and streaming synchronization across 100+ databases, message queues, and lakehouse formats.

- **[Mage (`mage-ai/mage-ai`)](https://github.com/mage-ai/mage-ai)** [![GitHub_Stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers)  
  Modern open-source hybrid data pipeline tool for building, running, and managing batch and streaming ETL/ELT connectors with Python, SQL, and R.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub_Stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Declarative, stateless stream processor written in Go with Bloblang mapping for connecting, enriching, and routing high-volume events across Kafka, S3, HTTP APIs, and databases.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Zero-ETL open-source SQL query engine built on PostgreSQL Foreign Data Wrappers enabling live querying across 140+ cloud and SaaS APIs without pre-building ingestion tables.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com/cloudquery/cloudquery)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudquery/cloudquery?style=social&color=white)](https://github.com/cloudquery/cloudquery/stargazers)  
  High-performance open-source ELT framework written in Go using Apache Arrow to sync cloud infrastructure APIs (AWS, GCP, Azure, Kubernetes, SaaS) into SQL databases and data lakes.

- **[Apache Flink CDC (`apache/flink-cdc`)](https://github.com/apache/flink-cdc)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink-cdc?style=social&color=white)](https://github.com/apache/flink-cdc/stargazers)  
  Distributed streaming data integration framework for Apache Flink enabling lock-free, end-to-end Change Data Capture from databases into lakehouses and warehouses.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Enterprise-grade visual dataflow and integration platform automating high-throughput routing, transformation, protocol mediation, and backpressure across edge and cloud systems.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Pythonic, lightweight open-source data ingestion library embedding directly into Python scripts, Airflow, or Dagster with automatic schema inference, normalization, and incremental state.

- **[Maxwell's Daemon (`zendesk/maxwell`)](https://github.com/zendesk/maxwell)** [![GitHub_Stars](https://img.shields.io/github/stars/zendesk/maxwell?style=social&color=white)](https://github.com/zendesk/maxwell/stargazers)  
  Lightweight open-source MySQL CDC utility reading binlogs and emitting row-level JSON changes directly to Kafka, Kinesis, RabbitMQ, or Google Pub/Sub.

- **[PeerDB (`PeerDB-io/peerdb`)](https://github.com/PeerDB-io/peerdb)** [![GitHub_Stars](https://img.shields.io/github/stars/PeerDB-io/peerdb?style=social&color=white)](https://github.com/PeerDB-io/peerdb/stargazers)  
  Purpose-built open-source PostgreSQL-to-data-warehouse CDC replication engine delivering ultra-fast initial loads and low-latency streaming into ClickHouse, BigQuery, Snowflake, and S3.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  GitOps-native open-source ELT and data pipeline hub orchestrating hundreds of Singer taps/targets, dbt transformations, and Great Expectations validations in version control.

- **[Bruin (`bruin-data/bruin`)](https://github.com/bruin-data/bruin)** [![GitHub_Stars](https://img.shields.io/github/stars/bruin-data/bruin?style=social&color=white)](https://github.com/bruin-data/bruin/stargazers)  
  All-in-one CLI data pipeline tool combining ingestion connectors, SQL/Python transformations, and built-in data quality checks in a single workflow.

- **[Embulk (`embulk/embulk`)](https://github.com/embulk/embulk)** [![GitHub_Stars](https://img.shields.io/github/stars/embulk/embulk?style=social&color=white)](https://github.com/embulk/embulk/stargazers)  
  Open-source parallel bulk data loader designed to transfer records reliably between various databases, cloud object storages, and file formats with plugin extensibility.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Metadata-driven, visual open-source data orchestration and ETL platform (successor to Pentaho Kettle) featuring hundreds of input/transform/output plugins.

- **[Sling (`slingdata-io/sling-cli`)](https://github.com/slingdata-io/sling-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/slingdata-io/sling-cli?style=social&color=white)](https://github.com/slingdata-io/sling-cli/stargazers)  
  Fast, lightweight CLI and Go-based ELT tool for moving data seamlessly between databases, cloud storage, and flat files with YAML configuration.

- **[Singer SDK (`meltano/sdk`)](https://github.com/meltano/sdk)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/sdk?style=social&color=white)](https://github.com/meltano/sdk/stargazers)  
  Leading open-source Python framework for rapidly building standardized, production-grade REST, GraphQL, and SQL data taps and targets with built-in pagination, auth, and state handling.

### 🧩 Additional Strong Open-Source Options

- **[Apache Iceberg](https://github.com/apache/iceberg)** and **[Delta Lake](https://github.com/delta-io/delta)** as open ACID lakehouse destination formats supporting schema evolution and upserts from CDC pipelines.
- **[Apache Airflow](https://github.com/apache/airflow)** and **[Dagster](https://github.com/dagster-io/dagster)** for scheduling, retrying, and monitoring Airbyte, dlt, and Meltano connector sync runs.
- **[OpenLineage](https://github.com/OpenLineage/OpenLineage)** for capturing automated dataset and column lineage across ingestion connectors and downstream warehouse tables.
- **[DuckDB](https://github.com/duckdb/duckdb)** as a fast, zero-infrastructure local target for testing `dlt` and `Airbyte` connector outputs during development.
- Many community **SQLMesh / dbt Source Packages** normalizing raw Fivetran, Airbyte, and dlt landing schemas into clean analytics models.

**Frameworks for building custom systems**: Combine **Airbyte + dlt / Singer SDK** (SaaS & API ELT connectors), **Debezium / PeerDB** (real-time database CDC), **Redpanda Connect / Apache NiFi** (streaming & protocol routing), **Dagster / Airflow** (orchestration & retries), and **OpenLineage** (end-to-end lineage) for a sovereign Data Integration & Connectors stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Integration-Connectors&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Integration-Connectors&type=date&legend=top-left)

## 💖 Support

Thank you for visiting **Awesome-Data-Integration-Connectors**! If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new connectors or updates
- 📢 **Sharing** it with your data engineering & analytics community

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
