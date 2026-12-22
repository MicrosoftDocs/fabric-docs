---
title: Retention and recovery in Fabric
description: Learn how retention and recovery work for deleted workspaces and items in Fabric, including retention periods and what gets restored.
author: naamatsafrir
ms.author: naamatsafrir
ms.reviewer: yuturchi, arthii
ms.custom: admin-portal
ms.topic: concept-article
ms.date: 11/09/2026
ai-usage: ai-assisted
---

# Retention and recovery in Fabric

Fabric has retention and recovery capabilities at both the workspace and item levels. When you delete workspaces or items, they enter a retention period during which you can restore them. These capabilities help protect against accidental deletions by giving you an opportunity to recover deleted content before it's permanently removed.

This article explains how retention and recovery work at both the workspace and item levels, so you can choose the right protection strategy for your Fabric content.

## Workspace retention vs. item retention

The following table compares workspace retention and item-level soft-delete and recovery:

| Feature | Collaborative workspace retention | My workspace retention | Item retention |
| --- | --- | --- | --- |
| **Applies when** | User deletes a collaborative workspace | *My workspace* is deleted | User deletes a [supported item](#supported-item-types) |
| **Default retention state** | Enabled | Enabled | Enabled |
| **Can an admin disable retention?** | No | No | Yes |
| **Minimum retention period** | 7 days | 30 days (fixed) | 3 days (when enabled) |
| **Maximum retention period** | 90 days | 30 days (fixed) | 90 days |

> [!NOTE]
> Personal workspaces (*My workspaces*) have a fixed 30-day retention period. You can't disable or change this retention period.

## Workspace retention

When you delete a workspace, Fabric doesn't permanently remove it immediately. Instead, it enters a configurable retention period during which you can restore it. At the end of the retention period, Fabric permanently removes the workspace and irreversibly deletes its contents.

The retention period for personal workspaces (*My workspaces*) is fixed at 30 days.

The default retention period for collaborative workspaces is seven days. You can change the retention period (from 7 to 90 days) by using the **Define workspace retention period** setting in **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings**.

Changing this setting also applies to collaborative workspaces that are already deleted. Fabric calculates the remaining retention from the current setting value rather than from the value that was in effect when the workspace was deleted. Decreasing the retention period can make an already deleted workspace eligible for immediate permanent deletion. For more information, see [How changing the retention period affects workspaces that are already deleted](workspace-retention.md#how-changing-the-retention-period-affects-already-deleted-workspaces).

During the retention period, you can restore a deleted workspace or permanently delete it before the retention period expires. For step-by-step instructions, see [Set up and manage workspace retention](workspace-retention.md).

## Item soft-delete and recovery

> [!NOTE]
> Item recovery is now enabled by default, with a retention period of three days. This default applies to tenants that never explicitly configured the **Fabric Item Recovery** setting and to newly created tenants. Fabric preserves settings that an admin explicitly configured, whether item recovery was explicitly turned on or off.

Fabric supports soft-delete and recovery for individual items within workspaces. When you delete a
supported item, it enters a retention period during which workspace contributors, members, and
admins can recover it. This feature provides an extra layer of data protection at the item level.

You can change the retention period (from 3 to 90 days) or turn item recovery off by using the **Fabric Item Recovery** setting in **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings**.

For step-by-step instructions on setting up item recovery and restoring or permanently deleting items, see [Recover or permanently delete items](item-recovery.md).

## Supported item types

The following item types support soft-delete and recovery:

- API for GraphQL
- Copy job
- Cosmos database
- Data agent *(preview)*
- Data pipeline
- Environment
- Graph index *(preview)*
- Graph queryset *(preview)*
- Healthcare data solutions
- KQL queryset
- Lakehouse
- Map *(preview)*
- Mirrored Azure Databricks catalog
- Mirrored database
- Mirrored Snowflake
- ML experiment
- ML model
- Notebook
- Ontology *(preview)*
- Real-Time Dashboard
- Spark job definition
- SQL database *(preview)*
- User data function
- Variable library
- Warehouse
- Warehouse snapshot

For supported item types, when the [Item Recovery setting](item-recovery.md#set-up-the-retention-period-for-deleted-items) is on
and someone deletes an item in a workspace through the Fabric UI or API, Fabric moves the item to
a soft-deleted state. You can't recover unsupported item types because Fabric irreversibly deletes
them.

Fabric plans to add support for more item types.

## Permissions for item recovery and deletion

The following table shows the permissions required to recover or permanently delete items:

| Action | Workspace Viewer | Workspace Contributor | Workspace Member | Workspace Admin |
| --- | --- | --- | --- | --- |
| Recover a deleted item | No | Yes | Yes | Yes |
| Permanently delete a recoverable item | No | No | No | Yes |

> [!NOTE]
> Different item types have different permissions for the delete operation. To learn more about the permissions for each item, see [Item permissions](../security/permission-model.md#item-permissions).

## What is restored when an item is recovered

When you recover an item, Fabric restores it to its original state before deletion. The recovery process preserves all properties, configurations, and relationships except shared item permissions.

### Name conflicts

If the item's name conflicts with an active item in the workspace, the behavior depends on how
you recover the item:

- **Workspace recycle bin** - The restore succeeds. Fabric automatically renames the restored item by appending an underscore and a generated numeric suffix, such as `Sales notebook_1787195281`. You can rename the item afterward.
- **REST API** - The recovery fails with `409 Conflict` and the error code `ItemDisplayNameAlreadyInUse`. The API doesn't rename the item. Rename the conflicting active item and retry the operation, or restore the item from the recycle bin instead.

Naming constraints depend on the item type. For example, recovering a notebook named `Sales`
isn't affected by an active lakehouse named `Sales`. However, warehouse snapshot names must
also differ from warehouse and SQL analytics endpoint names. See
[Warehouse snapshots](../data-warehouse/warehouse-snapshot.md#manage-snapshots).

For more information, see [Recover or permanently delete items](item-recovery.md#restore-a-deleted-item).

### OneLake catalog

Soft-deleted items don't appear in the catalog. After recovery, items reappear in the catalog with full functionality. The actions menu, edit capabilities, and hover cards work normally. Fabric restores Data Loss Prevention icons and policy tips. Favorite status and parent-child relationships are preserved. For more information, see [OneLake catalog overview](../governance/onelake-catalog-overview.md).

### Lineage and relations

Soft-deleted items don't appear in lineage views. After recovery, Fabric restores full lineage relations. For more information, see [Lineage](../governance/lineage.md).

### Governance and administration

When you soft-delete or recover items, Fabric also disables or restores governance and administration features:

- **Endorsement and tags** - Fabric restores endorsement status after recovery. Tags are fully restored in all views, including the workspace list and workspace lineage. Fabric also restores tag-based filtering and all tag associations. For more information, see [Endorsement overview](../governance/endorsement-overview.md).

- **Information protection** - Fabric reapplies Data Loss Prevention (DLP) policies after recovery and restores role-based access controls. Protection policies remain intact, sensitivity labels are preserved on recovered items, and last modified user information (UPN) is maintained. For more information, see [Data loss prevention for Fabric](../governance/data-loss-prevention-configure.md) and [Sensitivity labels in Fabric](../governance/sensitivity-label-default-label-policy.md).

- **Metadata scanning** - Metadata scanning doesn't return soft-deleted items. After recovery, scan results include the recovered items with all properties. For more information, see [Metadata scanning](../governance/governance-compliance-overview.md#metadata-scanning).

### Item share permissions

Fabric restores shared data after recovery, but it doesn't restore share permissions. After recovery, you need to re-share the item to make the shared data accessible again. For more information about sharing data warehouses, see [Share your data and manage permissions](../data-warehouse/share-warehouse-manage-permissions.md).

### Warehouse-specific recovery

When a warehouse is deleted, Fabric soft-deletes its associated snapshots as part of the same retention lifecycle. During the retention period, those snapshots remain recoverable with the warehouse. When you recover a warehouse, Fabric restores the warehouse along with its associated snapshots, ensuring that warehouse metadata, data, and snapshots are recovered together as part of the recovery process.

## Billing during the retention period

Item recovery doesn't introduce a separate billing meter. During the retention period, soft-deleted items continue to incur standard OneLake storage costs, which are billed at the same rate as active data. In addition, soft-deleted items might consume small amounts of Capacity Units (CUs) from workload background maintenance activity. For more information, see [OneLake compute and storage consumption](../onelake/onelake-consumption.md).

To stop incurring costs for a soft-deleted item, permanently delete it before the retention period expires. For more information, see [Recover or permanently delete items](item-recovery.md).

## Limitations of soft-delete and recovery

- Only specific item types support soft-delete and recovery. See [Supported item types](#supported-item-types) for details.
- Shared item permissions aren't restored after soft-delete and recovery. You need to re-share the item to restore access for other users.
- You can't delete [workspace folders](../fundamentals/workspaces-folders.md) that have soft-deleted items until you permanently delete all items in the folder.
- Only [tenant admins](roles.md) can set up item retention settings. Workspace admins can't change these settings at the workspace level.
- When item recovery is enabled, admin insights on the [Govern tab in the OneLake catalog](../governance/onelake-catalog-govern.md) reflect deleted items only after they're permanently deleted. Soft-deleted items that are still in the retention period don't appear as deleted in the insights.
- When item recovery is enabled, [Fabric workspace item events](../real-time-hub/create-streams-fabric-workspace-item-events.md) are generated throughout the item lifecycle. Soft-delete operations generate `Microsoft.Fabric.ItemSoftDeleteSucceeded` or `Microsoft.Fabric.ItemSoftDeleteFailed` events, recovery operations generate `Microsoft.Fabric.ItemRecoverSucceeded` or `Microsoft.Fabric.ItemRecoverFailed` events, and permanent delete operations continue to generate `Microsoft.Fabric.ItemDeleteSucceeded` or `Microsoft.Fabric.ItemDeleteFailed` events.

## Known issues

- If you use [Git integration](../cicd/git-integration/intro-to-git-integration.md) or [deployment pipelines](../cicd/deployment-pipelines/intro-to-deployment-pipelines.md), a Git sync or pipeline deployment might re-create an item that was previously soft-deleted. The version created by Git contains only the item definition and doesn't include data. If you need to restore the item's data, recover the soft-deleted item from the recycle bin, delete the copy created by Git, and then re-sync with Git to reconcile the workspace state.

## Related content

- [Set up and manage workspace retention](workspace-retention.md)
- [Recover or permanently delete items](item-recovery.md)
- [Manage workspaces](portal-workspaces.md)
- [Fabric administration overview](admin-overview.md)
