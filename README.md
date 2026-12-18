# Awesome-Distributed-Data-Compute

## Top Distributed Data Compute Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Distributed Data Processing Engines, MPP SQL Query Fabrics, Vectorized Execution, Distributed Python/AI Compute & Serverless Data Runtimes*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Distributed Data Compute**. These systems scale data transformation, petabyte-scale SQL analytics, distributed DataFrame operations, streaming ETL, and parallel ML/AI workloads across multi-node clusters—decoupling compute from storage to deliver elastic concurrency, vectorized SIMD execution, and fault-tolerant distributed task scheduling.



**Examples** include Palantir Compute Infrastructure, Databricks Compute, Snowflake Virtual Warehouses, AWS EC2/EMR, Google Cloud Compute (Dataproc/BigQuery), Azure Synapse, Modal, Anyscale, Coiled, and RunPod (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, distributed batch and streaming engines (Apache Spark, Apache Flink, Ray, Dask), federated MPP SQL engines (Trino, Presto, StarRocks, ClickHouse), and Rust/C++ vectorized query runtimes (DataFusion, Velox, Polars) — ideal for data engineers, distributed systems architects, ML infrastructure teams, and analytics engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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

## Open-Source GitHub Projects



- **[Apache Spark](https://github.com)**  

  Flagship open-source unified analytics engine for large-scale distributed data processing, SQL, structured streaming, and MLlib across Kubernetes, YARN, and standalone clusters.



- **[Ray (`ray-project/ray` & Ray Data)](https://github.com)**  

  Open-source distributed compute framework for Python featuring Ray Data for streaming, multi-node batch inference, and distributed ETL across heterogeneous CPU and GPU clusters.



- **[Dask (`dask/dask` & `dask/distributed`)](https://github.com)**  

  Flexible open-source parallel computing library in Python scaling pandas, NumPy, and Xarray DataFrames seamlessly across multi-core workstations and distributed clusters.



- **[Trino](https://github.com)**  

  High-concurrency, distributed MPP SQL query engine designed to run fast interactive analytical queries over petabyte-scale data lakes (Iceberg, Delta Lake, Hive) and federated databases.



- **[Presto (PrestoDB)](https://github.com)**  

  Open-source distributed SQL query engine originated at Meta for executing low-latency analytical workloads across decoupled storage systems.



- **[Apache Flink](https://github.com)**  

  Industry-standard open-source distributed stream and batch processing engine delivering stateful, exactly-once computation with low latency and high throughput.



- **[Apache DataFusion](https://github.com)**  

  Extensible, high-performance open-source query execution engine written in Rust built on Apache Arrow's columnar format, serving as the foundation for next-generation distributed compute systems.



- **[Ballista (Apache DataFusion Ballista)](https://github.com)**  

  Distributed compute platform implemented in Rust and powered by Apache Arrow and DataFusion, offering a Spark-like distributed scheduler with zero JVM garbage-collection overhead.



- **[Velox (Meta)](https://github.com)**  

  Open-source C++ vectorized database acceleration library providing reusable, SIMD-optimized execution operators for Presto, Apache Spark (via Apache Gluten), and analytical engines.



- **[Apache Gluten](https://github.com)**  

  Open-source middle layer that offloads Apache Spark SQL physical execution plans to native C++ vectorized engines (Velox and ClickHouse) for dramatic speedups.



- **[ClickHouse](https://github.com)**  

  High-performance open-source distributed column-oriented OLAP engine utilizing vectorized SIMD execution and sharded/replicated clusters for sub-second analytical compute.



- **[StarRocks](https://github.com)**  

  Next-generation open-source MPP analytical database with a native vectorized engine and cost-based optimizer for high-concurrency distributed joins over lakehouse tables.



- **[Apache Doris](https://github.com)**  

  Easy-to-operate, high-concurrency open-source MPP real-time data warehouse supporting vectorized execution, federated lakehouse querying, and elastic compute-storage separation.



- **[Polars](https://github.com)**  

  Blazing-fast multi-threaded DataFrame library written in Rust featuring lazy query optimization, out-of-core streaming execution, and Apache Arrow interoperability.



- **[DuckDB](https://github.com)**  

  Embeddable, vectorized in-process OLAP SQL engine capable of processing massive Parquet/Iceberg datasets on single nodes or powering serverless distributed worker architectures.



- **[Modin](https://github.com)**  

  Drop-in open-source acceleration library that scales pandas workflows across all available CPU cores and distributed clusters using Ray or Dask execution backends.



- **[Ibis](https://github.com)**  

  Portable open-source Python dataframe library providing a unified API that compiles analytical expressions down to 20+ distributed compute backends (Spark, Trino, DuckDB, ClickHouse, Polars).



- **[Apache Beam](https://github.com)**  

  Unified open-source programming model for defining portable batch and streaming data-parallel pipelines that execute across Apache Flink, Apache Spark, and Samza.



- **[Daft](https://github.com)**  

  Distributed Python DataFrame engine built in Rust and Apache Arrow optimized for multimodal AI workloads (images, JSON, embeddings, Parquet) across Ray and Kubernetes clusters.



- **[SkyPilot](https://github.com)**  

  Open-source multi-cloud compute broker and orchestrator for running distributed data, batch, and AI workloads across AWS, GCP, Azure, and Kubernetes with automatic spot recovery.



### Additional Strong Open-Source Options



- **[Apache Arrow & Arrow Flight](https://github.com)** — Cross-language columnar memory standard and high-speed RPC transport eliminating serialization bottlenecks between distributed compute nodes.

- **[Xorbits](https://github.com)** — Scalable open-source data science framework parallelizing pandas, NumPy, and scikit-learn workloads across distributed clusters.

- **[Volcano](https://github.com)** — CNCF open-source Kubernetes batch scheduler providing gang scheduling and fair-share queues for distributed Spark, Ray, and Flink jobs.

- **[KubeRay](https://github.com)** — Official Kubernetes operator for deploying, autoscaling, and managing fault-tolerant distributed Ray compute clusters.
