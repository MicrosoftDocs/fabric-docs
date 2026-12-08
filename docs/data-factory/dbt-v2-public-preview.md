---
title: Configure dbt Fusion 2.0.0 in dbt Job (Preview)
description: Learn how to configure and run dbt Fusion 2.0.0 (Preview) in Microsoft Fabric dbt Job.
ms.author: meghasony
ms.service: fabric
ms.subservice: data-factory
ms.topic: how-to
ms.date: 11/30/2026
ai-usage: ai-assisted
---

# Configure dbt Fusion 2.0.0 in dbt Job (Preview)

dbt Fusion 2.0.0 (Preview), powered by the Fusion engine, is the next generation of dbt, rebuilt in Rust for faster parsing, compilation, and execution. Microsoft Fabric dbt Job supports 2.0.0-preview.218, enabling you to run SQL transformations with built-in scheduling, orchestration, and monitoring.

The public preview supports Fabric Data Warehouse and Snowflake.

## Prerequisites

- A dbt Job that uses Fabric Data Warehouse or Snowflake.
- A dbt project and packages compatible with dbt Fusion 2.0.0. Test the project in a development environment before switching versions.

## Configure dbt Fusion 2.0.0

1. Open the dbt Job in your Fabric workspace.
1. Press **Ctrl+F5** to hard-refresh the page.

   > [!IMPORTANT]
   > The Fusion option appears only after a hard refresh.

1. Select **dbt configurations** > **General**.
1. In **Version**, select **Latest Fusion (preview)**.

   :::image type="content" source="media/dbt-v2-version-selection.png" alt-text="Screenshot showing the version setting in the General advanced settings for a Fabric dbt Job, with Latest Fusion (preview) selected and outlined in red." lightbox="media/dbt-v2-version-selection.png":::

1. Select **Apply**, and then run the job.

Schedules and pipeline activities use the version saved on the dbt Job. You can't select the version in a pipeline activity.

To return to dbt Core, select **Compatible** in **Version**, and then select **Apply**.

## Related content

- [dbt job in Microsoft Fabric overview](dbt-job-overview.md)
- [Configure a dbt job](dbt-job-configure.md)
- [Orchestrate a dbt Job in a pipeline](dbt-job-activity.md)
