---
title: Accept an IQ Sharing invitation
description: Learn how to review and accept a Share through IQ Sharing and access the resulting consumer-side items.
ms.reviewer: shivnarayanan
ms.topic: how-to
ms.date: 12/02/2026
ai-usage: ai-assisted
#customer intent: As a consumer, I want to accept a Share through IQ Sharing so that I can access shared items in my Fabric workspace.
---

# Accept an IQ Sharing invitation (preview)

As a consumer, accept an IQ Sharing invitation to access Fabric items shared by another organization. Fabric creates a **Share Subscription** and the corresponding consumer-side items in your selected workspace.

> [!NOTE]
> IQ Sharing is currently in preview. This preview is provided without a service-level agreement and isn't recommended for production workloads. Certain features might not be supported or might have constrained capabilities. For more information, see [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Prerequisites

Before you accept a Share:

- A Fabric administrator must enable **Enable Share Subscription Item (preview)**.
- You must receive the invitation URL from the producer.
- Meet the [requirements to accept a Share](#requirements-to-accept-a-share), including the required role in a destination workspace in the consumer tenant.

### Additional requirements for ontologies

To accept a Share that includes an ontology:

- Verify that the existing **Users can create ontology (preview) items** and **Users can create Fabric items** [settings](../../iq/ontology/overview-tenant-settings.md) are enabled.
- Select a workspace whose capacity is in the same region as the producer workspace's capacity.
- Verify with the producer that the Share includes all required lakehouse items.

## Accept a Share

1. Sign in to Fabric with the invited identity, and then open the invitation URL.

1. In **Preview incoming share**, review **Sent from**, **Share expiration**, and the entries under **Shared data**.

   :::image type="content" source="media/accept-share/incoming-share-empty.png" alt-text="Screenshot of Preview incoming share showing the producer, expiration date, shared lakehouse, and empty item name and workspace fields." lightbox="media/accept-share/incoming-share-empty.png":::

1. Enter a name for the **Share Subscription** in **Item name**.

1. Under **Select workspace**, select the consumer workspace where Fabric should create the **Share Subscription** and the corresponding consumer-side items.

1. Select **Accept and create item**.

   :::image type="content" source="media/accept-share/incoming-share-details.png" alt-text="Screenshot of Preview incoming share with an item name and destination workspace selected and the Accept and create item button enabled." lightbox="media/accept-share/incoming-share-details.png":::

1. Open the selected workspace and verify that it contains the **Share Subscription** and **Mirrored OneLake** items for the shared data sources. If the Share includes an ontology, verify that the workspace also contains the consumer ontology. Open the **Share Subscription** and confirm that the shared items have an **Active** status.

   :::image type="content" source="media/manage-share-subscription/share-subscription.png" alt-text="Screenshot of a Share Subscription showing two Mirrored OneLake items with Read permission and Active status, plus an expiration configuration." lightbox="media/manage-share-subscription/share-subscription.png":::

## What happens when a Share is accepted?

Fabric creates these items in the consumer's selected workspace:

| Item | Purpose |
| --- | --- |
| Share Subscription | Represents the consumer's accepted relationship to the producer's Share. It displays the shared items, configuration, and current status. |
| Mirrored OneLake | Represents the shared item's data in the consumer workspace and provides read-only access to that data. |
| Ontology (when included in the Share) | Provides the shared ontology with data bindings to Mirrored OneLake items for the included data sources. |

The producer's Share remains the source of the sharing relationship. Changes to its access or lifecycle affect the consumer's Share Subscription and corresponding shared items.

## How item sharing works

- IQ Sharing doesn't copy the producer's data. Fabric creates shortcuts in the consumer tenant that reference the shared data.
- For a shared ontology, Fabric copies the ontology metadata to the consumer tenant. The consumer ontology has data bindings to Mirrored OneLake items for the shared data sources.
- New tables added to the shared item automatically appear for the consumer.

## Known limitations

- When you share a lakehouse or warehouse, you share only its data. You don't share metadata such as views and stored procedures.
- You can't select individual tables. IQ Sharing shares the entire supported Fabric item.
- For ontology-specific restrictions, see [Ontology considerations](onelake-share-overview.md#ontology-considerations).

## Use the shared items

How you use shared items depends on the item type.

### Access shared data items

Mirrored OneLake items provide read-only access to the shared data without copying it from the producer's tenant.

| Experience | Current preview guidance |
| --- | --- |
| SQL queries | Fabric creates a SQL analytics endpoint for the Mirrored OneLake item. Use the SQL analytics endpoint to query the shared data with T-SQL. |
| Spark notebooks | Direct use of a Mirrored OneLake item isn't currently supported. Create a lakehouse, create shortcuts from it to the shared data, and attach the notebook to that lakehouse. |
| Semantic models | Direct use of a Mirrored OneLake item isn't supported. Create a lakehouse, create shortcuts from it to the shared data, and use the lakehouse with the semantic model. |
| Data agents | Direct use of a Mirrored OneLake item isn't currently supported. Use an intermediate lakehouse and shortcuts. |

### Use a shared ontology

Open the consumer ontology created in your workspace when you accepted the Share. Its metadata is copied from the producer ontology, and its data bindings reference Mirrored OneLake items for the shared lakehouse sources.

Consumer ontologies are read-only. Ask the producer to make definition changes; those changes automatically appear in the consumer ontology.

Shared ontologies work only with Ontology Agent and Operational Agent. They can't currently be used with data agents.

For source, dependency, and region restrictions, see [Ontology considerations](onelake-share-overview.md#ontology-considerations).

## Permissions and security

Review the permissions required to accept a Share and maintain access to its shared items.

### Requirements to accept a Share

You must be a named recipient of the Share and sign in with the invited identity. The invitation URL alone doesn't grant access.

You must also have the **Admin**, **Member**, or **Contributor** role in the destination workspace where Fabric creates the Share Subscription and corresponding consumer-side items. The **Viewer** role doesn't allow you to accept an invitation into that workspace.

### Workspace roles and Share Subscription permissions

Workspace roles grant the following permissions on Share Subscription items:

| Action | Item permission | Admin | Member | Contributor | Viewer |
| --- | --- | --- | --- | --- | --- |
| Delete a Share Subscription. | Write | Yes | Yes | Yes | No |
| View Share Subscription metadata, including the list of shared items. | Read | Yes | Yes | Yes | Yes |
| Read the shared data in Mirrored OneLake. | ReadAll | Yes | Yes | Yes | No |
| Share the Share Subscription item with others. | Reshare | Yes | Yes | No | No |

**Read** allows you to view metadata; it doesn't by itself grant access to the shared data. **ReadAll** allows you to read the shared data in Mirrored OneLake. The **Viewer** role doesn't grant **ReadAll**. Neither permission allows you to modify the producer's data. In this table, **No** means that the workspace role doesn't grant the permission.

### Continued access to shared data

Consumers receive read-only access to the shared data. Access depends on the Share creator retaining the required permissions on each source item:

- **Without OneLake security:** The creator must retain **Read** and **Reshare**.
- **With OneLake security:** The creator must retain **Write** and **Reshare**.

If the creator loses a required permission or access to the source item or workspace, consumers of that Share also lose access. Share expiration or recipient revocation can also end access. Permissions on the Share Subscription don't override these requirements.

For future production rollouts, plan to create Shares with a service principal so access doesn't depend on an individual user.

## Related content

- [IQ Sharing overview](onelake-share-overview.md)
- [Manage a Share Subscription in IQ Sharing](manage-share-subscription.md)
- [Create a OneLake shortcut](../shortcuts/create-onelake-shortcut.md)
