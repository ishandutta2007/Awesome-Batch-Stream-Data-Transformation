# Awesome-Batch-Stream-Data-Transformation

## Top Batch & Stream Data Transformation Ecosystem



<div align="center">

<img src="assets/banner.svg" alt="Awesome Batch & Stream Data Transformation Banner" width="100%" />

<br />

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Batch-Stream-Data-Transformation?style=social)](https://github.com/ishandutta2007/Awesome-Batch-Stream-Data-Transformation/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Batch-Stream-Data-Transformation?style=social)](https://github.com/ishandutta2007/Awesome-Batch-Stream-Data-Transformation/network/members)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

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

> The global data integration, ETL, and real-time stream processing market exceeds **$20 billion** and is rapidly converging around **unified batch-and-stream architectures** and **open lakehouse table formats** (`Apache Iceberg` and `Delta Lake`). Overall, the sector is **moderately concentrated** at the enterprise lakehouse and hyperscaler layer—where **AWS**, **Google Cloud**, **Databricks**, **Snowflake**, and **Palantir** capture the majority of large-scale spend—while remaining **moderately fragmented** across specialized managed **Apache Flink** providers (**Confluent**, **Ververica**), analytics engineering platforms (**dbt**, **SQLMesh**), and low-latency streaming databases (**RisingWave**, **Materialize**).

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial SaaS and managed cloud platforms for batch ETL/ELT and real-time stream data transformation. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Supported Paradigms & Engines | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[AWS Glue](https://amazon.com)** | **~$2.3T+ Market Cap** (NASDAQ: AMZN; $100B+ AWS annual revenue run rate) | 🟠 Serverless data integration and ETL service offering auto-scaling **Apache Spark**, **Ray**, visual Glue Studio, Data Catalog, and streaming ETL jobs. | Batch & Micro-Batch Streaming (`Apache Spark`, `Python Shell`, `Ray`) | **Pay-as-you-go DPU-hour** (**$0.44 per DPU-hour**; 1-minute minimum billing for Spark/Streaming) | **Always Free Tier** for Data Catalog (first 1M objects & 1M requests/month); pay-per-use compute |
| **[Google Cloud Dataflow](https://google.com)** | **~$2.2T+ Market Cap** (NASDAQ: GOOGL; $40B+ Google Cloud annual run rate) | ☁️ Fully managed, autoscaling serverless batch and stream processing service built on **Apache Beam** with streaming engine, GPU workers, and Dataflow SQL/ML. | Unified Batch & Streaming (`Apache Beam` in Java, Python, Go, SQL) | **Pay-as-you-go vCPU/RAM/PD-hr** (Starts **~$0.056/vCPU-hr** + **$0.003557/GB-hr**; FlexRS batch discounts) | **$300 in free credits for 90 days** for new Google Cloud accounts |
| **[Palantir Data Transformation (Foundry)](https://palantir.com)** | **~$200B+ Market Cap** (NYSE: PLTR; $3B+ annual revenue) | 🛡️ Enterprise data operating system featuring **Pipeline Builder**, **Code Repositories** (managed **Apache Spark** & **Apache Flink**), incremental builds, and Ontology sync. | Unified Batch, Incremental & Real-Time Streaming (`Spark`, `Flink`, `SQL`, `Python`) | **Starts at ~$10,000/month** (Enterprise deployments; consumption billed in Foundry compute-seconds with **0.2x vCPU multiplier**) | **Free Developer Tier** (**Palantir AIP / Foundry Developer Tier** with capped monthly storage & compute-seconds) |
| **[Databricks (Delta Live Tables / Workflows)](https://databricks.com)** | **$62B+ Valuation** ($10B+ raised, Series J; $3B+ ARR) | ⚡ Unified Data Intelligence Platform built on **Apache Spark**, **Photon** vectorized engine, **Lakeflow / Delta Live Tables**, and Unity Catalog for batch & streaming. | Unified Batch & Streaming (`Apache Spark`, `Photon`, `SQL`, `Python`, `Scala`) | **Pay-as-you-go DBU** (Starts **~$0.07–$0.15/DBU** for Jobs/SQL; **~$0.20–$0.36/DBU** for Delta Live Tables) | **14-day free trial** on AWS/Azure/GCP plus **Databricks Free Edition** for learning & prototyping |
| **[Snowflake (Snowpark & Dynamic Tables)](https://snowflake.com)** | **~$55B+ Market Cap** (NYSE: SNOW; $3.6B+ annual revenue) | ❄️ Cloud data platform enabling Python/Java/Scala data transformations via **Snowpark**, declarative incremental pipelines via **Dynamic Tables**, and **Streams & Tasks**. | Batch & Continuous Incremental Streaming (`SQL`, `Python`, `Java`, `Scala`) | **Consumption-based credits** (Starts **~$2.00–$4.00 per Snowflake Credit** depending on edition/cloud) | **$400 in free credits for 30 days** with full Snowpark and Dynamic Tables access |
| **[Confluent Cloud for Apache Flink](https://confluent.io)** | **~$8B+ Market Cap** (NASDAQ: CFLT; $960M+ annual revenue) | 🔄 Serverless cloud-native **Apache Flink** service tightly integrated with Confluent Kafka, Schema Registry, and Tableflow (`Iceberg`/`Delta`) for real-time stream processing. | True Event-at-a-Time Streaming & Batch (`Flink SQL`, `Java`, `Python`) | **Pay-as-you-go CFU-hour** (Starts **~$0.10–$0.12 per Confluent Flink Unit (CFU)-hour** + storage) | **$400 in free credits for 30 days** for new Confluent Cloud signups |
| **[dbt Cloud](https://getdbt.com)** | **$4.2B Valuation** ($414M+ raised, Series D unicorn) | 🧱 Enterprise analytics engineering platform for modular SQL/Python transformations, CI/CD slim builds, **dbt Mesh**, semantic layer, and visual DAG orchestration. | Warehouse Batch & Micro-Batch (`SQL` & `Python` pushdown to Snowflake, Databricks, BigQuery) | **$0/month** (Developer free seat); **$100/seat/month** (Team plan + **$0.01/model built** over 15K/mo) | **Permanent Free Tier** (1 developer seat, unlimited projects, 15,000 successful model builds/month) |


---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

Below is a curated list of leading open-source batch ETL, stream processing, SQL transformation, and lakehouse compute engines, **sorted by GitHub Stars_Count (descending)**:

| Project | GitHub_Stars | Paradigm & Language | Description |
|:---|:---|:---|:---|
| **[Pathway](https://github.com/pathwaycom/pathway)** | [![GitHub_Stars](https://img.shields.io/github/stars/pathwaycom/pathway?style=social&color=white)](https://github.com/pathwaycom/pathway/stargazers) | Unified Batch & Streaming (`Python`, `Rust`) | High-throughput Python data processing framework with a Rust engine for real-time streaming, incremental ETL, and LLM pipelines. |
| **[Apache Spark](https://github.com/apache/spark)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers) | Distributed Batch & Micro-Batch (`Scala`, `Python`, `SQL`) | Unified analytics engine for large-scale batch data processing, Structured Streaming, SQL, and distributed machine learning. |
| **[DuckDB](https://github.com/duckdb/duckdb)** | [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | Single-Node Analytical Batch (`C++`, `SQL`) | Fast in-process analytical SQL database for local batch ETL, Parquet/Iceberg querying, and embedded data transformation. |
| **[Polars](https://github.com/pola-rs/polars)** | [![GitHub_Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers) | Single-Node / Lazy DataFrame (`Rust`, `Python`) | Blazingly fast DataFrame library powered by Apache Arrow, lazy query optimization, and streaming out-of-core execution. |
| **[Apache Kafka (Kafka Streams)](https://github.com/apache/kafka)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers) | Event Streaming & Stream Processing (`Java`, `Scala`) | Distributed event streaming platform with Kafka Streams for stateful, fault-tolerant stream transformations. |
| **[Apache Flink](https://github.com/apache/flink)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers) | Stateful Stream & Batch (`Java`, `Scala`, `Python`, `SQL`) | Industry-standard distributed engine for stateful computations over unbounded event streams and bounded batch datasets. |
| **[dbt Core](https://github.com/dbt-labs/dbt-core)** | [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) | Warehouse SQL/Python Transformation (`Python`, `SQL`) | Open-source analytics engineering CLI for modular SQL/Python data modeling, testing, and documentation in cloud warehouses. |
| **[Apache SeaTunnel](https://github.com/apache/seatunnel)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers) | Distributed Data Integration (`Java`) | High-performance, distributed data integration tool supporting both batch and streaming synchronization across 100+ connectors. |
| **[Apache DataFusion](https://github.com/apache/datafusion)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers) | Extensible Query Engine (`Rust`, `SQL`) | Embeddable, high-performance query execution framework built on Apache Arrow for custom batch and streaming engines. |
| **[Apache Iceberg](https://github.com/apache/iceberg)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers) | Open Lakehouse Table Format (`Java`, `Python`, `Rust`) | High-performance open table format for huge analytic datasets supporting ACID transactions, time travel, and streaming writes. |
| **[RisingWave](https://github.com/risingwavelabs/risingwave)** | [![GitHub_Stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers) | Streaming SQL Database (`Rust`, `SQL`) | PostgreSQL-compatible distributed SQL streaming database for incremental materialized views and real-time analytics. |
| **[Apache Beam](https://github.com/apache/beam)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/beam?style=social&color=white)](https://github.com/apache/beam/stargazers) | Unified Batch & Streaming SDK (`Java`, `Python`, `Go`) | Unified programming model for defining portable batch and streaming data-parallel pipelines across Flink, Spark, and Dataflow. |
| **[Arroyo](https://github.com/ArroyoSystems/arroyo)** | [![GitHub_Stars](https://img.shields.io/github/stars/ArroyoSystems/arroyo?style=social&color=white)](https://github.com/ArroyoSystems/arroyo/stargazers) | Distributed Stream Processing (`Rust`, `SQL`) | Distributed stream processing engine written in Rust, designed for low-latency SQL and stateful streaming pipelines. |
| **[SQLMesh](https://github.com/TobikoData/sqlmesh)** | [![GitHub_Stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers) | Data Transformation & Virtual Data Environments (`Python`, `SQL`) | Next-generation SQL data transformation framework with column-level lineage, virtual data environments, and incremental execution. |
| **[Feldera](https://github.com/feldera/feldera)** | [![GitHub_Stars](https://img.shields.io/github/stars/feldera/feldera?style=social&color=white)](https://github.com/feldera/feldera/stargazers) | Incremental Computation Engine (`Rust`, `SQL`) | Continuous analytics engine powered by DBSP theory for incremental SQL views over streaming and batch data. |
| **[Bytewax](https://github.com/bytewax/bytewax)** | [![GitHub_Stars](https://img.shields.io/github/stars/bytewax/bytewax?style=social&color=white)](https://github.com/bytewax/bytewax/stargazers) | Python Stream Processing (`Python`, `Rust`) | Python-native stream processing framework built on Timely Dataflow for real-time event transformation and enrichment. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Batch-Stream-Data-Transformation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Batch-Stream-Data-Transformation&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Batch & Stream Data Transformation**! 🙏

If you find this curated directory helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with your data engineering & streaming community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates!

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request to add new batch ETL tools, stream processing engines, or updated pricing/benchmarks.

---

## ⚖️ Disclaimer

Pricing, free tier limits, market caps, and GitHub Stars_Counts are subject to change over time. Always verify current commercial terms on each vendor's official website.
