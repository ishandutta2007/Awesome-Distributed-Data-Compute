# Awesome-Distributed-Data-Compute

# Top Distributed Data Compute Ecosystem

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

- **[Palantir Foundry Compute Infrastructure](https://palantir.com)**  
  Enterprise data operating system orchestrating multi-engine distributed compute (Spark, Flink, containerized Python/SQL transforms) with automatic data lineage, branch-aware builds, and granular resource governance.

- **[Databricks Compute (Photon & Serverless)](https://databricks.com)**  
  Cloud-native unified data and AI compute platform featuring auto-scaling clusters, the C++ vectorized Photon query engine, GPU pools, and instant serverless SQL and notebook compute.

- **[Snowflake Virtual Warehouses](https://snowflake.com)**  
  Independent, auto-scaling MPP (Massively Parallel Processing) compute clusters that query shared cloud storage concurrently without resource contention across BI, ETL, and Snowpark workloads.

- **[AWS EC2 & Amazon EMR](https://amazon.com)**  
  Elastic cloud compute and managed big-data framework for running distributed Apache Spark, Hive, Presto, Trino, and Flink clusters across EC2 Spot/On-Demand instances, EKS, and EMR Serverless.

- **[Google Cloud Compute Engine & Dataproc](https://google.com)**  
  High-performance cloud virtual machines and managed Apache Spark/Hadoop/Flink service featuring sub-90-second cluster spin-up, autoscaling policies, and preemptible VM support.

- **[Microsoft Azure Synapse Analytics](https://microsoft.com)**  
  Unified cloud analytics service combining dedicated and serverless SQL pools, managed Apache Spark compute, and data integration pipelines.

- **[Modal](https://modal.com)**  
  Serverless cloud compute platform allowing Python engineers to fan out thousands of parallel CPU/GPU containers in milliseconds for distributed data pipelines, embeddings, and batch inference.

- **[Anyscale](https://anyscale.com)**  
  Managed cloud platform created by the authors of Ray for running distributed data ingestion (Ray Data), AI training, and scalable Python compute clusters without infrastructure management.

- **[Coiled](https://coiled.io)**  
  Cloud-hosted compute platform that provisions ephemeral, auto-scaling Dask and Python clusters in your own AWS, GCP, or Azure account in seconds for large-scale data processing.

- **[RunPod](https://runpod.io)**  
  Distributed GPU and CPU cloud compute platform offering serverless autoscaling workers and dedicated multi-node pods for high-throughput AI data processing and inference.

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
