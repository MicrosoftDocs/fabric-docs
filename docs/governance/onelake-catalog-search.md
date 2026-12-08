---
title: Search the OneLake Catalog
description: "Learn how to search for Microsoft Fabric items and objects across workspaces by using the OneLake catalog, and how to filter and refine results."
author: bardarchevits
ms.author: t-bard
ms.topic: how-to
ms.date: 12/01/2026
ai-usage: ai-assisted

#customer intent: As a Fabric user, I want to search for items and objects across workspaces so that I can find and open the content I need.
---

# Search for Microsoft Fabric items and objects in the OneLake catalog

Find Fabric items and objects that you can access or discover across workspaces by using the OneLake catalog.

In this article, you use OneLake catalog search to narrow results and access the Fabric content you need.

## Prerequisites

- Access to Microsoft Fabric.
- For object searches, an administrator must enable the [**Users can find objects in search** tenant setting](../admin/tenant-settings-index.md), and you need access to the item that contains the object.

## Search from anywhere in Fabric

Search from any Fabric page by using the search box at the top of the page. Search by name or by words in an item's or object's description.

1. Select the search box at the top of the page.

1. Enter all or part of an item, object, or workspace name. The instant results show up to five of the most relevant matches.

1. Select a result in the instant results to open it.

1. To see more results, press <kbd>Enter</kbd> or select **Show more results**. The full results page opens with your query.

:::image type="content" source="media/onelake-catalog-search/fabric-search-instant-results-panel.png" alt-text="Screenshot of Microsoft Fabric with the search box open, showing instant results for &quot;Sales&quot; and recent files listed below." lightbox="media/onelake-catalog-search/fabric-search-instant-results-panel.png":::

## Review search results

Use the result cards to compare matches and identify the item or object you need.

1. Review the result cards, which appear in order of relevance by default. Each card shows the result's name and type, along with available information such as workspace, domain, description, endorsement, and sensitivity label.

1. For an object such as a table, check the card for the item that contains it. The card highlights matches in fields.

:::image type="content" source="media/onelake-catalog-search/onelake-catalog-search-results-page.png" alt-text="Screenshot of search results page showing query &quot;Sales&quot; with item cards, filters for type, Sensitivity label and endorsement, and a results list." lightbox="media/onelake-catalog-search/onelake-catalog-search-results-page.png":::

## Refine search results

Apply filters on the full results page to reduce the number of matches.

1. Select the **Type** or **Endorsement** filter.

1. Select one or more values in the filter. When you select multiple values in one filter, the results include matches for any of those values.

1. To narrow the results further, select values in another filter. Available filter values adjust to your query and selections.

1. Continue through the results page to see more matches. Your query and filters stay in place.

1. If you don't find what you need, shorten your query or remove a filter.

## Open or inspect a result

After you find a result, open it or inspect its available metadata and actions.

- **Open a result:** Select an item in the results or select **Open** to open it in its editor or viewer mode. For an object, the containing item opens with that object selected. This action depends on your permissions.

- **View result details:** Use the result's details action to inspect its available metadata and actions. For more information, see [View item details](onelake-catalog-item-details.md).

:::image type="content" source="media/onelake-catalog-search/onelake-catalog-search-result-details.png" alt-text="Screenshot of search result details showing name, workspace, description, and confidential label." lightbox="media/onelake-catalog-search/onelake-catalog-search-result-details.png":::

## Continue search with Copilot

To use this option, Copilot must be enabled for you, and its capacity and region requirements must be met. For setup requirements, see [Enable and configure Copilot in Microsoft Fabric](../fundamentals/copilot-enable-fabric.md).

Pass your search query to Copilot in Fabric to explore the results with follow-up questions.

1. On the results page, select **Continue with Copilot**. This action passes your search query to Copilot in Fabric.

1. Ask a follow-up question about your search.

:::image type="content" source="media/onelake-catalog-search/fabric-catalog-search-bar-copilot.png" alt-text="Screenshot of the Microsoft Fabric search bar with the query Sales and the Continue with Copilot button." lightbox="media/onelake-catalog-search/fabric-catalog-search-bar-copilot.png":::

## Considerations and limitations

- Search shows items you have access to and items you can discover and request access to. Available actions depend on your permissions.

- If the tenant setting [Users can find objects in search](../admin/tenant-settings-index.md) is off, search is limited to top-level items. You can find objects only when you have access to the item that contains them.

- OneLake catalog search currently returns tables only from lakehouses, semantic models, and mirrored databases. It doesn't return tables from other item types.

## Related content

- [OneLake catalog overview](onelake-catalog-overview.md)

- [Find and explore data in the OneLake catalog](onelake-catalog-explore.md)

- [View item details in the OneLake catalog](onelake-catalog-item-details.md)

- [Catalog Search REST API](/rest/api/fabric/core/catalog/search)
