# Awesome-Batch-Stream-Data-Transformation

# Top Batch & Stream Data Transformation Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Batch & Stream Data Transformation

> 🌟 A curated directory of leading managed cloud data transformation platforms, serverless stream processing engines, open-source distributed compute frameworks, SQL-first transformation toolkits, and incremental streaming databases for **Unified Batch & Real-Time Pipelines**, **Lakehouse ETL/ELT**, and **Stateful Event Processing**.

---

## 📌 Overview

As modern data platforms unify historical warehouse analytics with sub-second operational event streams, **Batch & Stream Data Transformation** engines power continuous CDC pipelines, lakehouse medallion architectures (`Bronze -> Silver -> Gold`), real-time feature engineering, and declarative SQL modeling.

This repository tracks the end-to-end batch and stream transformation stack:
- ☁️ **SaaS / Hosted Platforms**: Enterprise lakehouse and ontology transformation suites (**Databricks**, **Palantir Foundry**, **Snowflake Snowpark**), serverless cloud ETL/streaming runtimes (**Google Cloud Dataflow**, **AWS Glue**, **Confluent Cloud for Apache Flink**, **Ververica Cloud**), and SQL-native transformation platforms (**dbt Cloud**, **RisingWave Cloud**, **Materialize**).
- 🛠️ **Open-Source GitHub Projects**: Distributed batch & streaming engines (**Apache Spark**, **Apache Flink**, **Apache Beam**, **Apache SeaTunnel**, **Bytewax**, **Arroyo**), SQL transformation & compilation frameworks (**dbt Core**, **SQLMesh**, **Dataform**), streaming SQL databases (**RisingWave**, **ksqlDB**, **Pathway**, **Feldera**), and high-speed single-node engines (**Polars**, **DuckDB**, **DataFusion**).
- 📑 **Open Lakehouse & Messaging Standards**: Open table formats (`Apache Iceberg`, `Delta Lake`, `Apache Hudi`, `Apache Paimon`) and streaming protocols (`Apache Kafka`, `Apache Pulsar`, `Apache Arrow Flight`, `Substrait`) enabling engine interoperability.

---

## 📑 Table of Contents

- [💡 What is Batch & Stream Data Transformation?](#-what-is-batch-and-stream-data-transformation)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Batch & Stream Data Transformation?

| Paradigm / Layer | Execution Model | Primary Focus |
|:---|:---|:---|
| **Distributed Batch & Micro-Batch** | Bounded Datasets & Scheduled DAGs | 📦 High-throughput ETL/ELT processing over petabyte-scale object storage (`Iceberg`, `Delta`, `Parquet`) using engines like Spark, Polars, and dbt. |
| **Stateful Stream Processing** | Unbounded Event Streams & Watermarks | ⚡ Sub-second windowed aggregations, event-time joins, complex event processing (CEP), and CDC enrichment over Kafka/Pulsar using Flink, Beam, or Arroyo. |
| **Incremental Streaming SQL** | Materialized Views & DBSP | 🔄 Maintaining live, continuously updated SQL materialized views over streaming sources without manual checkpoint or state-backend tuning (`RisingWave`, `Materialize`, `Feldera`). |

---

## 📊 Sector Overview & Market Dynamics

> The global data integration, ETL, and real-time stream processing market exceeds **$20 billion** and is rapidly converging around **unified batch-and-stream architectures** and **open lakehouse table formats** (`Apache Iceberg` and `Delta Lake`). Enterprise workloads are consolidating onto lakehouse compute giants (**Databricks**, **Snowflake Snowpark**, **Palantir Foundry**), hyperscaler serverless runners (**AWS Glue**, **Google Cloud Dataflow**), and managed **Apache Flink** providers (**Confluent**, **Ververica**), while analytics engineering teams standardize on **dbt** and **SQLMesh** and low-latency operational teams adopt **RisingWave** and **Materialize**.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial SaaS and managed cloud platforms for batch ETL/ELT and real-time stream data transformation. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Supported Paradigms & Engines | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Google Cloud Dataflow](https://google.com)** | **~$2.2T+ Market Cap** (NASDAQ: GOOGL; $40B+ Google Cloud annual run rate) | ☁️ Fully managed, autoscaling serverless batch and stream processing service built on **Apache Beam** with streaming engine, GPU workers, and Dataflow SQL/ML. | Unified Batch & Streaming (`Apache Beam` in Java, Python, Go, SQL) | **Pay-as-you-go vCPU/RAM/PD-hr** (Starts **~$0.056/vCPU-hr** + **$0.003557/GB-hr**; FlexRS batch discounts) | **$300 in free credits for 90 days** for new Google Cloud accounts |
| **[AWS Glue](https://amazon.com)** | **~$2.3T+ Market Cap** (NASDAQ: AMZN; $100B+ AWS annual revenue run rate) | 🟠 Serverless data integration and ETL service offering auto-scaling **Apache Spark**, **Ray**, visual Glue Studio, Data Catalog, and streaming ETL jobs. | Batch & Micro-Batch Streaming (`Apache Spark`, `Python Shell`, `Ray`) | **Pay-as-you-go DPU-hour** (**$0.44 per DPU-hour**; 1-minute minimum billing for Spark/Streaming) | **Always Free Tier** for Data Catalog (first 1M objects & 1M requests/month); pay-per-use compute |
| **[Palantir Data Transformation (Foundry)](https://palantir.com)** | **~$200B+ Market Cap** (NYSE: PLTR; $3B+ annual revenue) | 🛡️ Enterprise data operating system featuring **Pipeline Builder**, **Code Repositories** (managed **Apache Spark** & **Apache Flink**), incremental builds, and Ontology sync. | Unified Batch, Incremental & Real-Time Streaming (`Spark`, `Flink`, `SQL`, `Python`) | **Custom enterprise pricing** (Consumption-based compute/storage vCPU-hours + platform licensing) | **Free Developer Tier** (**Palantir AIP / Foundry Developer Tier** with free monthly compute quota) |
| **[Databricks (Delta Live Tables / Workflows)](https://databricks.com)** | **$62B+ Valuation** ($10B+ raised, Series J; $3B+ ARR) | ⚡ Unified Data Intelligence Platform built on **Apache Spark**, **Photon** vectorized engine, **Lakeflow / Delta Live Tables**, and Unity Catalog for batch & streaming. | Unified Batch & Streaming (`Apache Spark`, `Photon`, `SQL`, `Python`, `Scala`) | **Pay-as-you-go DBU** (Starts **~$0.07–$0.15/DBU** for Jobs/SQL; **~$0.20–$0.36/DBU** for Delta Live Tables) | **14-day free trial** on AWS/Azure/GCP plus **Databricks Free Edition** for learning & prototyping |
| **[Snowflake (Snowpark & Dynamic Tables)](https://snowflake.com)** | **~$55B+ Market Cap** (NYSE: SNOW; $3.6B+ annual revenue) | ❄️ Cloud data platform enabling Python/Java/Scala data transformations via **Snowpark**, declarative incremental pipelines via **Dynamic Tables**, and **Streams & Tasks**. | Batch & Continuous Incremental Streaming (`SQL`, `Python`, `Java`, `Scala`) | **Consumption-based credits** (Starts **~$2.00–$4.00 per Snowflake Credit** depending on edition/cloud) | **$400 in free credits for 30 days** with full Snowpark and Dynamic Tables access |
| **[Confluent Cloud for Apache Flink](https://confluent.io)** | **~$8B+ Market Cap** (NASDAQ: CFLT; $960M+ annual revenue) | 🔄 Serverless cloud-native **Apache Flink** service tightly integrated with Confluent Kafka, Schema Registry, and Tableflow (`Iceberg`/`Delta`) for real-time stream processing. | True Event-at-a-Time Streaming & Batch (`Flink SQL`, `Java`, `Python`) | **Pay-as-you-go CFU-hour** (Starts **~$0.10–$0.12 per Confluent Flink Unit (CFU)-hour** + storage) | **$400 in free credits for 30 days** for new Confluent Cloud signups |
| **[dbt Cloud](https://getdbt.com)** | **$4.2B Valuation** ($414M+ raised, Series D unicorn) | 🧱 Enterprise analytics engineering platform for modular SQL/Python transformations, CI/CD slim builds, **dbt Mesh**, semantic layer, and visual DAG orchestration. | Warehouse Batch & Micro-Batch (`SQL` & `Python` pushdown to Snowflake, Databricks, BigQuery) | **$0/month** (Developer free seat); **$100/seat/month** (Team plan + **$0.01/model built** over 15K/mo) | **Permanent Free Tier** (1 developer seat, unlimited projects, 15,000 successful model builds/month) |
