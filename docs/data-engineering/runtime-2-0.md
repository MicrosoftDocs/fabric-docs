---
title: Runtime 2.0 in Fabric
description: Learn about Apache Spark-based Runtime 2.0 in Fabric, including its features, capabilities, and best practices for your data engineering and data science solutions.
ms.reviewer: arali
ms.topic: overview
ms.custom:
ms.date: 10/22/2026
ai-usage: ai-assisted
---

# Fabric Runtime 2.0 (GA)

Fabric Runtime delivers seamless integration within the Fabric ecosystem, offering a robust environment for data engineering and data science projects powered by Apache Spark.

This article introduces Fabric Runtime 2.0, the latest generally available (GA) and default runtime in Microsoft Fabric. Runtime 2.0 is the default selection for new workspaces and environment items. It provides features and components for scalable analytics and advanced workloads.

Fabric Runtime 2.0 incorporates the following components and upgrades designed to enhance your data processing capabilities:
- Apache Spark 4.1
- Operating System: Azure Linux 3.0 (Mariner 3.0)
- Java: 21
- Scala: 2.13
- Python: 3.13
- Delta Lake: 4.2
- R: 4.5.2

> [!IMPORTANT]
> Fabric runtime release channels let you test upcoming runtime changes early and validate workload compatibility before updates become the default. This approach helps reduce unexpected production disruptions and provides greater control over runtime upgrades. Learn more about [release channels](./release-channels.md).

> [!TIP]
> Use Runtime 2.0 with the [native execution engine](./native-execution-engine-overview.md)
> for supported workloads to benefit from the latest enhancements, performance improvements,
> and a longer support window. [Runtime 1.3](./runtime-1-3.md) is in the end of support
> announced (EOSA) stage. If you're using Runtime 1.3, validate workload compatibility and
> [plan your migration to Runtime 2.0](./runtime-2-0-migration-guide.md).
> Enable the native execution engine at the environment level so that new jobs and notebook
> sessions attached to that environment inherit the setting.

## Enable Runtime 2.0

New workspaces and environment items use Runtime 2.0 by default. If your workspace or environment uses an earlier runtime, follow these steps to select Runtime 2.0 after validating workload compatibility. An environment item's runtime selection overrides the workspace default for notebooks and Spark job definitions attached to that environment.

### Enable Runtime 2.0 in Workspace settings

To set Runtime 2.0 as the default for your entire workspace:

1. Navigate to the **Workspace settings** page within your Fabric workspace.

    :::image type="content" source="media\mrs\runtime-2.png" alt-text="Screenshot showing where to select runtime version for Workspace settings." lightbox="media\mrs\runtime-2.png":::

1. Select the **Data Engineering/Science** tab and then select **Spark settings**.
1. Select the **Environment** tab.
1. Under the **Runtime version** dropdown, select **2.0 (Spark 4.1, Delta 4.2)** and save your changes. 
1. Runtime 2.0 is set as the default runtime for your workspace.


### Enable Runtime 2.0 in an Environment item

To use Runtime 2.0 with specific notebooks or Spark job definitions:

1. Create a new **Environment** item or open an existing one. 
1. Under the **Runtime** dropdown, select **2.0 (Spark 4.1, Delta 4.2)**, **Save**, and **Publish** your changes. 

    :::image type="content" source="media\mrs\runtime-2-environment.png" alt-text="Screenshot showing where to select runtime version for Environment item." lightbox="media\mrs\runtime-2-environment.png":::
    
1. Next, use this **Environment** item with your **Notebook** or **Spark Job Definition**.

You can now start working with the newest improvements and functionalities introduced in Fabric Runtime 2.0 (Spark 4.1 and Delta Lake 4.2).

> [!NOTE]
> Before changing an existing workspace or environment to Runtime 2.0, validate your libraries, Spark settings, and workloads. For compatibility considerations and a staged migration process, see [Migrate from Runtime 1.3 to Runtime 2.0](./runtime-2-0-migration-guide.md).

> [!TIP]
> For up-to-date information, a detailed list of changes, and specific release notes for Fabric runtimes, check and subscribe [Spark Runtimes Releases and Updates](https://github.com/microsoft/synapse-spark-runtime).

## Key highlights

### Performance and execution engine enhancements

Fabric Runtime 2.0 includes the [Native Execution Engine](./native-execution-engine-overview.md), which provides significant performance improvements over open-source Spark. The engine uses vectorized processing to accelerate Spark queries on lakehouse infrastructure without requiring code changes.

Key performance features in Runtime 2.0:

- **Up to six times faster**: Benchmarks show up to six times faster performance compared to open-source Spark on TPC-DS workloads.
- **Vectorized CSV and JSON parsing**: Generally available native parsers accelerate CSV
  and JSON ingestion and query workloads.

To learn about the engine, supported capabilities, and current limitations, see the
[Native execution engine overview](./native-execution-engine-overview.md).

To enable the native execution engine, see [Native execution engine for Fabric Data Engineering](./native-execution-engine-overview.md).

### Apache Spark 4.1

[Apache Spark 4.0](https://spark.apache.org/news/spark-4-0-0-released.html) marked a significant milestone as the inaugural release in the 4.x series, embodying the collective effort of the vibrant open-source community. Fabric Runtime 2.0 now runs on [Apache Spark 4.1](https://spark.apache.org/news/spark-4-1-1-released.html), which builds on that foundation with additional improvements. 

In this version, Spark SQL is significantly enriched with powerful new features designed to boost expressiveness and versatility for SQL workloads, such as VARIANT data type support, SQL user-defined functions, session variables, pipe syntax, and string collation. PySpark sees continuous dedication to both its functional breadth and the overall developer experience, bringing a native plotting API, a new Python Data Source API, support for Python UDTFs, and unified profiling for PySpark UDFs, alongside numerous other enhancements. Structured Streaming evolves with key additions that provide greater control and ease of debugging, notably the introduction of the Arbitrary State API v2 for more flexible state management and the State Data Source for easier debugging.

You can check the full list and detailed changes here: 
* [Apache Spark 4.0](https://spark.apache.org/releases/spark-release-4-0-0.html).
* [Apache Spark 4.1](https://spark.apache.org/releases/spark-release-4.1.1.html).

> [!NOTE]
> In Spark 4.x, SparkR is deprecated and might be removed in a future version.

### Delta Lake 4.2

Delta Lake 4.2 builds on previous Delta Lake releases, continuing the commitment to making Delta Lake interoperable across formats, easier to work with, and more performant. It includes powerful new features, performance optimizations, and foundational enhancements for the future of open data lakehouses. 

For the full list and detailed changes introduced with Delta Lake 3.3, 4.0, 4.1, and 4.2, see:

* [Delta Lake 3.3](https://github.com/delta-io/delta/releases/tag/v3.3.0)
* [Delta Lake 4.0](https://github.com/delta-io/delta/releases/tag/v4.0.0)
* [Delta Lake 4.1](https://github.com/delta-io/delta/releases/tag/v4.1.0)
* [Delta Lake 4.2](https://github.com/delta-io/delta/releases/tag/v4.2.0)

### Data layout and optimization

Runtime 2.0 supports data layout and optimization features for Delta tables:

- **Z-ordering**: Organize data within Delta table files by specified columns to improve query performance for filtered queries.
- **Liquid Clustering**: A flexible clustering approach that automatically optimizes data layout without manual maintenance.
- **Parallel Delta snapshot loading**: The native execution engine loads Delta table snapshots in parallel, reducing query startup time for large tables.

> [!IMPORTANT]
> Delta Lake 4.2 specific features are experimental and only work on Spark experiences, such as Notebooks and Spark Job Definitions. If you need to use the same Delta Lake tables across multiple Microsoft Fabric workloads, don't enable those features. To learn more about which protocol versions and features are compatible across all Microsoft Fabric experiences, see [Delta Lake table format interoperability](../fundamentals/delta-lake-interoperability.md).

## Compute management in Runtime 2.0

Runtime 2.0 supports the following compute management features:

- **Resource profiles**: Configure predefined resource allocations for Spark sessions to match workload requirements and control costs.
- **Custom live pools (preview)**: Create dedicated, pre-warmed Spark pools that reduce session startup time. Custom live pools are available in preview for Runtime 2.0 workloads.

## Limitations and notes

- Delta Lake 4.x specific features are experimental and only work on Spark experiences, such as notebooks and Spark job definitions. If you need to use the same Delta Lake tables across multiple Fabric workloads, don't enable those features. For more information, see [Delta Lake table format interoperability](../fundamentals/delta-lake-interoperability.md).
- The VS Code extension for Fabric Spark supports Runtime 2.0 for notebook and Spark job definition development.

## Related content

* [Migrate from Runtime 1.3 to Runtime 2.0](./runtime-2-0-migration-guide.md)
* [Apache Spark Runtimes in Fabric - Overview, Versioning, and Multiple Runtimes Support](./runtime.md)
* [Spark Core migration guide](https://spark.apache.org/docs/latest/core-migration-guide.html)
* [SQL, Datasets, and DataFrame migration guides](https://spark.apache.org/docs/latest/sql-migration-guide.html)
* [Structured Streaming migration guide](https://spark.apache.org/docs/latest/streaming/ss-migration-guide.html)
* [MLlib (Machine Learning) migration guide](https://spark.apache.org/docs/latest/ml-migration-guide.html)
* [PySpark (Python on Spark) migration guide](https://spark.apache.org/docs/latest/pyspark-migration-guide.html)
* [SparkR (R on Spark) migration guide](https://spark.apache.org/docs/latest/sparkr-migration-guide.html)