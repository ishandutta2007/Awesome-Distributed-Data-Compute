<p align="center">
  <img src="assets/banner.svg" alt="Awesome Distributed Data Compute Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discrrd&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Distributed-Data-Compute/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHbb followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Distributed Data Compute

**Curated List of Top Distributed Data Compute Platforms, MPP SQL Query Engines, Vectorized Execution Runtimes & Serverless AI Compute**

*Focused on Distributed Data Processing Engines, MPP SQL Query Fabrics, Vectorized SIMD Execution, Distributed Python/AI Compute & Serverless Data Runtimes*

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Distributed Data Compute**. These systems scale data transformation, petabyte-scale SQL analytics, distributed DataFrame operations, streaming ETL, and parallel ML/AI workloads across multi-node clusters—decoupling compute from storage to deliver elastic concurrency, vectorized SIMD execution, and fault-tolerant distributed task scheduling.

> **Open-source emphasis:** Every major active project for self-hosting—including distributed batch and streaming engines (Apache Spark, Apache Flink, Ray, Dask), federated MPP SQL engines (ClickHouse, Trino, Presto, StarRocks, Apache Doris), and Rust/C++ vectorized query runtimes (DataFusion, Velox, Polars, DuckDB)—sorted by GitHub stars.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [☕ Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **distributed data compute and cloud analytics market** is estimated at **$110B–$130B+ annually** (spanning cloud data warehousing, managed Spark/SQL platforms, and serverless AI/GPU compute), growing at ~20%+ YoY. The sector is **moderately concentrated** at the foundational infrastructure and enterprise lakehouse layer—where hyperscalers (Google Cloud, Microsoft Azure, AWS) and platform leaders (Databricks, Snowflake, Palantir) capture the majority of enterprise spend—while remaining **highly fragmented** across specialized niches such as serverless GPU neoclouds (Modal, RunPod), Rust/C++ vectorized engines (DataFusion, Velox, Polars), and distributed Python/AI orchestration (Ray, Dask, Coiled).

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Compute Engine & Dataproc](https://google.com)** | High-performance cloud VMs and managed Apache Spark/Hadoop/Flink service featuring sub-90-second cluster spin-up, autoscaling, and preemptible VM support. | Compute Engine from ~$0.0076/hr (`e2-micro`); Dataproc management fee $0.01/vCPU/hr + VM costs. | **Always-Free:** 1 `e2-micro` VM/mo (US regions), 30 GB disk. **Trial:** $300 credits for 90 days (Dataproc has no always-free tier). | **~$3.5T** Market Cap (~$471B TTM revenue, Alphabet) |
| **[Microsoft Azure Synapse Analytics](https://microsoft.com)** | Unified cloud analytics service combining dedicated and serverless SQL pools, managed Apache Spark compute, and data integration pipelines. | Serverless SQL from **$5.00/TB** processed; Dedicated SQL (`DW100c`) from **~$1.20/hr**. | **Trial:** $200 Azure credit for 30 days + 12 months of select free Azure services (no perpetual Synapse free tier). | **~$3.0T+** Market Cap ($331.8B FY26 revenue, Microsoft) |
| **[AWS EC2 & Amazon EMR](https://amazon.com)** | Elastic cloud compute and managed big-data framework for running distributed Apache Spark, Hive, Presto, Trino, and Flink clusters across EC2, EKS, and EMR Serverless. | EC2 from ~$0.0104/hr (`t3.micro`); EMR service fee from ~$0.011/hr + EC2 instance costs. | **12-Month Free Tier:** 750 hrs/mo of `t2.micro`/`t3.micro` EC2 + 30 GB EBS (EMR has no dedicated free tier). | **~$2.81T** Market Cap (~$797.4B TTM revenue, Amazon) |
| **[Palantir Foundry Compute Infrastructure](https://palantir.com)** | Enterprise data operating system orchestrating multi-engine distributed compute (Spark, Flink, containerized Python/SQL transforms) with data lineage and governance. | Pilot/discovery entry from £1 (UK G-Cloud framework); cloud compute billed per vCPU/GPU; enterprise contracts start at $100K+/yr. | **Developer Sandbox (`build.palantir.com`):** Persistent free tier capped at ~5 users, ~50 ontology object types, and governed LLM API rate limits. | **~$415B–$460B** Market Cap ($4.48B FY25 / ~$8.15B FY26E revenue) |
| **[Databricks Compute (Photon & Serverless)](https://databricks.com)** | Cloud-native unified data and AI compute platform featuring auto-scaling clusters, the C++ vectorized Photon query engine, GPU pools, and serverless SQL. | Jobs Compute from **$0.15/DBU** (Classic) or **$0.35/DBU** (Serverless); SQL from **$0.22/DBU** + cloud VM costs. | **Trial:** 14-day free trial with **$400** in platform credits (cloud VM costs still apply). **Free Edition:** Serverless-only learning tier with strict quotas. | **$236B** Valuation ($8B+ ARR) |
| **[Snowflake Virtual Warehouses](https://snowflake.com)** | Independent, auto-scaling MPP compute clusters that query shared cloud storage concurrently without resource contention across BI, ETL, and Snowpark workloads. | Standard Edition from **$2.00/credit**; Enterprise from **$3.00/credit**; Business Critical from **$4.00/credit**. | **Trial:** 30-day free trial with **$400** in free usage credits. | **~$100B** Enterprise Value ($4.68B FY26 revenue) |
| **[Modal](https://modal.com)** | Serverless cloud compute platform allowing Python engineers to fan out thousands of parallel CPU/GPU containers in milliseconds for data pipelines and batch inference. | Starter at **$0/mo** + per-second compute; Team plan from **$250/mo** (includes $100/mo credits). | **Always-Free Starter:** **$30/mo** in compute credits, 3 seats, 100–250 container concurrency, 1 TiB/mo egress. | **$15.8B** Valuation ($1B ARR) |
| **[Anyscale](https://anyscale.com)** | Managed cloud platform created by the authors of Ray for running distributed data ingestion (Ray Data), AI training, and scalable Python compute clusters. | Pay-as-you-go per-second compute starting at **$0/mo** base fee, scaled by CPU/GPU instance type. | **Trial:** **$100** in free Anyscale signup credits to test clusters and AI workloads. | **~$1.65B** Valuation ($100M+ ARR) |
| **[RunPod](https://runpod.io)** | Distributed GPU and CPU cloud compute platform offering serverless autoscaling workers and dedicated multi-node pods for high-throughput AI data processing. | Community Cloud GPUs from **$0.16/hr** (RTX A5000) or **$0.34/hr** (RTX 4090); Secure Cloud from **$0.27/hr**. | **Prepaid Only:** No permanent free tier or blanket free trial credits; requires loading minimum prepaid credit (at least 1 hr of chosen GPU). | **$1B** Valuation ($325M+ ARR) |
| **[Coiled](https://coiled.io)** | Cloud-hosted compute platform that provisions ephemeral, auto-scaling Dask and Python clusters in your own AWS, GCP, or Azure account in seconds. | Free tier at **$0/mo**; Basic from **$100/mo** (2 seats); Professional from **$500/mo** (6 seats) + $0.05/CPU-hr overages. | **Always-Free Tier:** **500 CPU-hours/mo** ($25/mo platform value), 1 seat, 1 workspace, hard cap with no overages. | **~$26M** Raised (~$2M–$3M est. ARR, Private) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-performance open-source distributed column-oriented OLAP engine utilizing vectorized SIMD execution and sharded/replicated clusters for sub-second analytical compute.

- **[Apache Spark](https://github.com/apache/spark)** [![GitHub stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Flagship open-source unified analytics engine for large-scale distributed data processing, SQL, structured streaming, and MLlib across Kubernetes, YARN, and standalone clusters.

- **[Ray (`ray-project/ray` & Ray Data)](https://github.com/ray-project/ray)** [![GitHub stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Open-source distributed compute framework for Python featuring Ray Data for streaming, multi-node batch inference, and distributed ETL across heterogeneous CPU and GPU clusters.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Embeddable, vectorized in-process OLAP SQL engine capable of processing massive Parquet/Iceberg datasets on single nodes or powering serverless distributed worker architectures.

- **[Polars](https://github.com/pola-rs/polars)** [![GitHub stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Blazing-fast multi-threaded DataFrame library written in Rust featuring lazy query optimization, out-of-core streaming execution, and Apache Arrow interoperability.

- **[Apache Flink](https://github.com/apache/flink)** [![GitHub stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Industry-standard open-source distributed stream and batch processing engine delivering stateful, exactly-once computation with low latency and high throughput.

- **[Apache Arrow & Arrow Flight](https://github.com/apache/arrow)** [![GitHub stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Cross-language columnar memory standard and high-speed RPC transport eliminating serialization bottlenecks between distributed compute nodes.

- **[Presto (PrestoDB)](https://github.com/prestodb/presto)** [![GitHub stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Open-source distributed SQL query engine originated at Meta for executing low-latency analytical workloads across decoupled storage systems.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Easy-to-operate, high-concurrency open-source MPP real-time data warehouse supporting vectorized execution, federated lakehouse querying, and elastic compute-storage separation.

- **[Apache Hadoop](https://github.com/apache/hadoop)** [![GitHub stars](https://img.shields.io/github/stars/apache/hadoop?style=social&color=white)](https://github.com/apache/hadoop/stargazers)  
  Foundational open-source framework for distributed storage (HDFS), cluster resource management (YARN), and batch MapReduce processing.

- **[Apache Druid](https://github.com/apache/druid)** [![GitHub stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  High-performance, real-time distributed analytics database designed for sub-second OLAP queries on streaming and batch event data.

- **[Dask (`dask/dask`)](https://github.com/dask/dask)** [![GitHub stars](https://img.shields.io/github/stars/dask/dask?style=social&color=white)](https://github.com/dask/dask/stargazers)  
  Flexible open-source parallel computing library in Python scaling pandas, NumPy, and Xarray DataFrames seamlessly across multi-core workstations and distributed clusters.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  High-concurrency, distributed MPP SQL query engine designed to run fast interactive analytical queries over petabyte-scale data lakes (Iceberg, Delta Lake, Hive) and federated databases.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation open-source MPP analytical database with a native vectorized engine and cost-based optimizer for high-concurrency distributed joins over lakehouse tables.

- **[SkyPilot](https://github.com/skypilot-org/skypilot)** [![GitHub stars](https://img.shields.io/github/stars/skypilot-org/skypilot?style=social&color=white)](https://github.com/skypilot-org/skypilot/stargazers)  
  Open-source multi-cloud compute broker and orchestrator for running distributed data, batch, and AI workloads across AWS, GCP, Azure, and Kubernetes with automatic spot recovery.

- **[Modin](https://github.com/modin-project/modin)** [![GitHub stars](https://img.shields.io/github/stars/modin-project/modin?style=social&color=white)](https://github.com/modin-project/modin/stargazers)  
  Drop-in open-source acceleration library that scales pandas workflows across all available CPU cores and distributed clusters using Ray or Dask execution backends.

- **[Apache DataFusion](https://github.com/apache/datafusion)** [![GitHub stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Extensible, high-performance open-source query execution engine written in Rust built on Apache Arrow's columnar format, serving as the foundation for next-generation distributed compute systems.

- **[RisingWave](https://github.com/risingwavelabs/risingwave)** [![GitHub stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  Distributed SQL streaming database built in Rust that processes real-time event streams and maintains incrementally updated materialized views over cloud object storage.

- **[Apache Beam](https://github.com/apache/beam)** [![GitHub stars](https://img.shields.io/github/stars/apache/beam?style=social&color=white)](https://github.com/apache/beam/stargazers)  
  Unified open-source programming model for defining portable batch and streaming data-parallel pipelines that execute across Apache Flink, Apache Spark, and Samza.

- **[Ibis](https://github.com/ibis-project/ibis)** [![GitHub stars](https://img.shields.io/github/stars/ibis-project/ibis?style=social&color=white)](https://github.com/ibis-project/ibis/stargazers)  
  Portable open-source Python dataframe library providing a unified API that compiles analytical expressions down to 20+ distributed compute backends (Spark, Trino, DuckDB, ClickHouse, Polars).

- **[Hazelcast](https://github.com/hazelcast/hazelcast)** [![GitHub stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers)  
  Distributed in-memory compute and stream processing platform combining low-latency data grids with real-time event stream processing.

- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Realtime distributed OLAP datastore built to deliver scalable, low-latency analytical queries on streaming and offline datasets.

- **[Volcano](https://github.com/volcano-sh/volcano)** [![GitHub stars](https://img.shields.io/github/stars/volcano-sh/volcano?style=social&color=white)](https://github.com/volcano-sh/volcano/stargazers)  
  CNCF open-source Kubernetes batch scheduler providing gang scheduling and fair-share queues for distributed Spark, Ray, and Flink jobs.

- **[Daft](https://github.com/Eventual-Inc/Daft)** [![GitHub stars](https://img.shields.io/github/stars/Eventual-Inc/Daft?style=social&color=white)](https://github.com/Eventual-Inc/Daft/stargazers)  
  Distributed Python DataFrame engine built in Rust and Apache Arrow optimized for multimodal AI workloads (images, JSON, embeddings, Parquet) across Ray and Kubernetes clusters.

- **[Velox (Meta)](https://github.com/facebookincubator/velox)** [![GitHub stars](https://img.shields.io/github/stars/facebookincubator/velox?style=social&color=white)](https://github.com/facebookincubator/velox/stargazers)  
  Open-source C++ vectorized database acceleration library providing reusable, SIMD-optimized execution operators for Presto, Apache Spark (via Apache Gluten), and analytical engines.

- **[KubeRay](https://github.com/ray-project/kuberay)** [![GitHub stars](https://img.shields.io/github/stars/ray-project/kuberay?style=social&color=white)](https://github.com/ray-project/kuberay/stargazers)  
  Official Kubernetes operator for deploying, autoscaling, and managing fault-tolerant distributed Ray compute clusters.

- **[Ballista (Apache DataFusion Ballista)](https://github.com/apache/datafusion-ballista)** [![GitHub stars](https://img.shields.io/github/stars/apache/datafusion-ballista?style=social&color=white)](https://github.com/apache/datafusion-ballista/stargazers)  
  Distributed compute platform implemented in Rust and powered by Apache Arrow and DataFusion, offering a Spark-like distributed scheduler with zero JVM garbage-collection overhead.

- **[Apache Gluten](https://github.com/apache/gluten)** [![GitHub stars](https://img.shields.io/github/stars/apache/gluten?style=social&color=white)](https://github.com/apache/gluten/stargazers)  
  Open-source middle layer that offloads Apache Spark SQL physical execution plans to native C++ vectorized engines (Velox and ClickHouse) for dramatic speedups.

- **[Xorbits](https://github.com/xorbitsai/xorbits)** [![GitHub stars](https://img.shields.io/github/stars/xorbitsai/xorbits?style=social&color=white)](https://github.com/xorbitsai/xorbits/stargazers)  
  Scalable open-source data science framework parallelizing pandas, NumPy, and scikit-learn workloads across distributed clusters.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Distributed-Data-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Distributed-Data-Compute&type=date&legend=top-left)

---

## ☕ Support

Thank you for exploring **Awesome Distributed Data Compute**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new distributed compute engines
- 📢 **Share** it with your data engineering, ML infrastructure, and distributed systems teams
- ☕ **Buy me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007) to support ongoing curation and updates!
