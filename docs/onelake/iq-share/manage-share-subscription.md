---
title: Manage a Share Subscription in IQ Sharing
description: Learn how consumers review and delete a Share Subscription created through IQ Sharing.
ms.reviewer: shivnarayanan
ms.topic: how-to
ms.date: 12/02/2026
ai-usage: ai-assisted
#customer intent: As a consumer, I want to manage a Share Subscription so that I can understand and navigate the shared items available to me.
---

# Manage a Share Subscription in IQ Sharing (preview)

As a consumer, use the **Share Subscription** created when you accepted an IQ Sharing invitation to review the Share's status, expiration, and shared items.

> [!NOTE]
> IQ Sharing is currently in preview. This preview is provided without a service-level agreement and isn't recommended for production workloads. Certain features might not be supported or might have constrained capabilities. For more information, see [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## View Share information

You can also find your Share Subscriptions in the OneLake catalog.

1. Open the workspace where you accepted the Share.

1. Open the Share Subscription.

1. Review the Share name and **Shared with you** label.

1. Review the **Shared items** and **Configuration** cards. The configuration card displays the required expiration date.

   :::image type="content" source="media/manage-share-subscription/share-subscription.png" alt-text="Screenshot of a Share Subscription showing its shared-item count, expiration configuration, Mirrored OneLake items, permissions, and status." lightbox="media/manage-share-subscription/share-subscription.png":::

## View the items included in the Share

1. In the Share Subscription, select **Items**.

1. Review each entry under **Shared data**. The list shows the item name, type, permission, sensitivity, status, and last-modified information.

Consumer-side items depend on the shared item type. Shared data sources are represented by Mirrored OneLake items. A shared ontology creates a consumer ontology with data bindings to the shared sources.

## Access shared data items

Open the Mirrored OneLake item for the shared data source. It provides read-only access to the producer's data through shortcuts.

## Access shared ontologies

Open the consumer ontology in your workspace. Its data bindings reference Mirrored OneLake items for the shared lakehouse sources.

You can't edit the consumer ontology definition. Ask the producer to make changes.

## Receive updates

Update behavior depends on what changed:

- **Tables in shared data items:** Table additions and deletions appear automatically.
- **Ontology definitions:** Producer definition changes appear automatically.
- **Items included in the Share:** Refresh the Share Subscription after the producer adds or removes items, including required lakehouse dependencies.

If a required source is missing, ask the producer to include it in the Share. Refreshing alone doesn't grant access to an unshared source.

## Delete or unsubscribe

Delete the Share Subscription to unsubscribe from the Share. Fabric removes the corresponding shared items from the consumer's workspace. The producer isn't notified.

## Related content

- [IQ Sharing overview](onelake-share-overview.md)
- [Accept an IQ Sharing invitation](accept-share.md)
- [Manage a Share with IQ Sharing](manage-share.md)
