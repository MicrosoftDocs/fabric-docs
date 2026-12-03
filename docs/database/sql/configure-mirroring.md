---
title: Configure table mirroring
description: Configure table mirroring for SQL database in Fabric to choose which tables mirror to OneLake. Follow these steps to reduce unnecessary data movement.
ms.date: 12/01/2026
ms.topic: how-to
---

# Configure table mirroring
In this tutorial, learn how to select which tables in your SQL database in Fabric are mirrored to OneLake.

By default, SQL database in Fabric replicates supported tables and their supported columns to OneLake, subject to [mirroring limitations](mirroring-limitations.md), including a maximum of 1,000 mirrored tables. If you don’t need every supported table, you can select only the tables that you want to replicate. This reduces unnecessary data movement and keeps replicated data focused on the workloads that need it. You can change your selection at any time.

## Prerequisites

- You need an existing Fabric capacity. If you don't have Fabric Capacity, [start a Fabric trial](../../fundamentals/fabric-trial.md).

- [Create a new workspace](../../fundamentals/workspaces.md) or use an existing Fabric workspace.

- [Create a new SQL database](create.md) or use an existing SQL database.

## Configure replication

1.  Open your SQL database in the Fabric editor.

1. Select the **Replication** tab.

3.  Select **Configure replication** button.

    This will open **Manage your mirroring configuration** blade, with all tables selected by default.

    * Deselect the tables that you don’t want to replicate, and then select **Apply Changes**.

    > [!NOTE]
    > Deselecting a table removes its mirrored copy from OneLake.

1. Switch to the **Replication** tab on your SQL database in Fabric and select **Monitor replication** to verify the changes.

## Related Content

- [Mirroring to OneLake Overview](mirroring-overview.md)

- [Frequently asked questions for mirroring SQL database in Fabric](mirroring-faq.yml)

- [How to: Secure mirrored data in Microsoft Fabric SQL database](mirroring-secure.md)

- [Monitor Fabric mirrored SQL database replication](mirroring-monitor.md)
