---
title: dbt Job in Microsoft Fabric
description: Learn how to use dbt job in Microsoft Fabric to transform your data with SQL.
ms.reviewer: akurnala
ms.date: 08/19/2026
ms.topic: overview
ms.custom:
  - dbt
ai-usage: ai-assisted
---

# dbt job in Microsoft Fabric

A [dbt](https://docs.getdbt.com/) job brings the power of dbt (Data Build Tool) directly into the Fabric experience. You can transform data with SQL in a familiar, unified environment. Build, test, and deploy dbt models on top of your Fabric data warehouse or other supported data platforms—no need to install local tools or manage external orchestration.

dbt Job in Microsoft Fabric is generally available (GA). You can develop and manage transformation logic entirely within Fabric. Author your models, define dependencies, and run tests in one place while you use Fabric's enterprise-grade security and governance.

Fabric integrates with dbt Core and supports dbt Fusion 2.0.0 (Preview) for select adapters, providing:

- No-code setup for onboarding and configuration
- Native scheduling and monitoring to keep workflows reliable and transparent
- Visual insights into dbt runs, tests, and lineage—all within the same workspace as your pipelines and reports

This approach combines the flexibility of code-first development with the simplicity of low-code orchestration so analytics and engineering teams can collaborate and scale transformations across the organization.

## Required permissions and access

- In your Fabric workspace, you need a [Contributor role](/fabric/fundamentals/roles-workspaces) or higher to create or manage dbt jobs.
- For the target Fabric Data Warehouse, you need [read/write permissions](/fabric/data-warehouse/share-warehouse-manage-permissions#manage-permissions) to run dbt transformations.
- You need both build and read/write access to linked datasets and connections.

## Supported adapters and runtime

You can connect a dbt job to multiple data sources by using supported adapters. An adapter is a connector that allows dbt to work with a specific data platform by handling connections, running SQL transformations, and managing platform-specific behavior.

In Fabric, a dbt job runtime is a managed execution environment that provides a consistent and secure way to run dbt jobs. It simplifies execution by offering a versioned environment that includes dbt capabilities, ensuring reliability and performance across workloads. Currently, when you create a dbt job, it uses **dbt job runtime V1.0** by default.

The following table shows the adapters supported in dbt jobs, along with the runtime and adapter versions available in the managed execution environment.

| Adapter Name | Adapter Package | Adapter version | dbt job runtime version | Supported dbt core version | Python version |
|---|---|---|---|---|---|
| Fabric Data Warehouse | dbt-fabric | 1.10.0 | 1.0 | 1.11 | 3.12 |
| Fabric Lakehouse | dbt-fabricspark | 1.12.2 | 1.0 | 1.11 | 3.12 |
| Azure SQL Database | dbt-sqlserver | 1.9.1 | 1.0 | 1.11 | 3.12 |
| PostgreSQL Database | dbt-postgres | 1.10.0 | 1.0 | 1.11 | 3.12 |
| Snowflake | dbt-snowflake | 1.11.5 | 1.0 | 1.11 | 3.12 |


> [!NOTE]
> This matrix reflects versions available in the Fabric-managed dbt job runtime. 
>
> V1.0 is the latest dbt job runtime version in Fabric.
>
> Adapter versions and dbt versions are updated regularly to include new features, performance improvements, and platform compatibility updates. For adapter configuration and setup, refer to [Configure a dbt job](dbt-job-configure.md).

### dbt Fusion 2.0.0 (Preview)

In addition to dbt Core, dbt Job supports dbt Fusion 2.0.0 (Preview), using version `2.0.0-preview.218`.

The preview is available for the following adapters:

- Fabric Data Warehouse
- Snowflake

To configure the Fusion engine, see [Configure dbt Fusion 2.0.0 in dbt Job (Preview)](dbt-v2-public-preview.md).

## Limitations

- **No build caching**: The service compiles and executes a project fresh from the source. dbt artifacts from previous runs aren't available for recompilation.
- **Adapter constraints**: Some partner adapters aren't yet supported in Fabric. See [the current supported adapters](#supported-adapters-and-runtime).
- **Outbound access protection:** When workspace outbound access protection is enabled, connections to other workspaces and to external data sources need connection rules, and dbt Job blocks public and Git-based dbt packages. See [dbt Job connections](../security/workspace-outbound-access-protection-data-factory.md#dbt-job-connections-preview).
- **Maximum run duration**: A dbt job run can't currently take longer than one hour. Longer runs fail with a token or timeout error. To work around this limit, split the work into smaller runs that each finish in under one hour. For example, chain several [dbt job activities](dbt-job-activity.md#dbt-job-activity-advanced-settings) in a pipeline, and use **Select** or **Exclude** in each activity to run a different set of models.
- **GitHub project location**: When you run a dbt project from a GitHub repository, you must place the `dbt_project.yml` file in the root directory of the repository.
- **GitHub authentication**: Connecting a dbt project from a GitHub repository currently supports authentication by using a classic personal access token (PAT) only.

## Related content

- [Step-by-step dbt job tutorial](dbt-job-sample-tutorial.md)
- [Create a new dbt job](dbt-job-how-to.md)
- [Configure a dbt job](dbt-job-configure.md)
- [Configure dbt Fusion 2.0.0 in dbt Job (Preview)](dbt-v2-public-preview.md)
- [dbt Official Documentation](https://docs.getdbt.com/)
