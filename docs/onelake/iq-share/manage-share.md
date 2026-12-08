---
title: Manage a Share with IQ Sharing
description: Learn how producers review recipients and configurations and manage the lifecycle of a Share through IQ Sharing.
ms.reviewer: shivnarayanan
ms.topic: how-to
ms.date: 12/02/2026
ai-usage: ai-assisted
#customer intent: As a producer, I want to manage a Share through IQ Sharing so that I can control recipients and access to shared items.
---

# Manage a Share with IQ Sharing (preview)

As a producer, manage the **Share** you created with IQ Sharing. Use it to review shared items, manage recipients, and check acceptance status and expiration.

> [!NOTE]
> IQ Sharing is currently in preview. This preview is provided without a service-level agreement and isn't recommended for production workloads. Certain features might not be supported or might have constrained capabilities. For more information, see [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Workspace roles and Share permissions

Workspace roles grant the following permissions on Share items:

| Action | Required permissions on the item | Admin | Member | Contributor | Viewer |
| --- | --- | --- | --- | --- | --- |
| Update the Share's scope or contents. | Write | Yes | Yes | No | No |
| Delete a Share. | Write | Yes | Yes | Yes | No |
| Revoke a Share. | Write | Yes | Yes | Yes | No |
| View Share metadata. | Read | Yes | Yes | Yes | Yes |
| Share the Share item with others. | Reshare | Yes | Yes | No | No |

These permissions apply to the **Share item**. They don't replace the [permissions required on the source items](create-share.md#source-item-permissions) included in the Share. In this table, **No** means that the workspace role doesn't grant the permission.

## View a Share

You can also find your Shares in the OneLake catalog.

1. Open the workspace that contains the Share.

1. Open the Share.

1. On **Items**, review the shared item, permission, sensitivity, status, and last-modified information.

1. Select **Recipients** to review the intended recipients and their acceptance status.

1. Select **Configurations** to review the Share expiration.

   :::image type="content" source="media/manage-share/created-share.png" alt-text="Screenshot of a Share showing the Items, Recipients, and configuration areas, Share URL, acceptance status, and expiration." lightbox="media/manage-share/created-share.png":::

## Add a recipient

1. Open the Share.

1. Select **Recipients**.

1. Add one or more users or service principals to the Share.

## Revoke a recipient

1. Open the Share.

1. Select **Recipients**.

1. Revoke the user or service principal.

The recipient immediately loses access to the shared items. When the recipient refreshes the Share Subscription, Fabric deletes the corresponding shared items from the consumer workspace. As a result, downstream items that depend on the shared data, such as data agents and semantic models, might become unusable.

## Share expiration

Every Share requires an expiration date. The expiration configuration defines when access ends. After the expiration date, consumers lose access to the shared items. An expired Share can't be extended.

## Manage shared data items

Add or remove data items to control the scope of the Share.

### Add data items

Open the Share and add the supported data items you want to share. Consumers refresh their Share Subscriptions to receive the added items.

### Remove data items

Open the Share and remove the data items you no longer want to share. Consumers refresh their Share Subscriptions to reflect the removed items.

Before removing a lakehouse item, check whether a shared ontology depends on it. Removing a required source can disrupt the consumer ontology.

## Manage shared ontologies

Manage ontology definitions and their shared data source dependencies from the producer workspace.

### Update an ontology definition

Make definition changes in the producer ontology. Changes automatically appear in consumer ontologies, which are read-only.

### Add a data source

When you add a lakehouse data source to the producer ontology, explicitly add the lakehouse item to the existing Share. The lakehouse must reside in the same workspace as the producer ontology.

Adding a binding doesn't automatically share the source or grant consumers access. Consumers refresh their Share Subscriptions to receive the newly included source item. You don't need to create a new Share.

## Delete a Share

> [!WARNING]
> Deleting a Share removes access to its shared content for all consumers. Before you delete it, confirm the affected recipients.

## Related content

- [IQ Sharing overview](onelake-share-overview.md)
- [Create a Share with IQ Sharing](create-share.md)
- [Manage a Share Subscription in IQ Sharing](manage-share-subscription.md)
