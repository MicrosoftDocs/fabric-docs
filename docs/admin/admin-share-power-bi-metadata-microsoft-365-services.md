---
title: Metadata passed from Microsoft Fabric to Microsoft Graph
description: Learn how Microsoft Fabric shares metadata with Microsoft 365 through Microsoft Graph, what information flows, and how admins turn this tenant setting on or off.
ms.reviewer: jadelynray
ms.topic: concept-article
ms.date: 12/10/2026
LocalizationGroup: Admin
ai-usage: ai-assisted
#customer intent: As a Fabric admin, I need to know what information is passed from Fabric and Microsoft Graph to Microsoft 365.
---

# Share data with your Microsoft 365 services

This article helps Microsoft Fabric administrators and decision makers understand how and where Fabric metadata is used.

The **Share Fabric data with your Microsoft 365 services** tenant setting controls whether Power BI and Fabric automatically send information about your organization's Fabric content to Microsoft 365. When an admin turns on this setting, Fabric sends details about your reports, dashboards, and other content to Microsoft 365 in the background. No user action is required for this sharing to occur. Microsoft 365 uses this information to help users find and return to their Fabric content through search results, the Quick Access list on Office.com, and personalized recommendations.

This information flows through [Microsoft Graph](/graph/overview). The setting is turned on by default when your Fabric tenant and Microsoft 365 tenant are in the same geographic region.

> [!IMPORTANT]
> Users in Microsoft 365 experiences only see metadata for Power BI items that they have permission to view in Power BI. Power BI continues to enforce the user's permissions, including row-level security (RLS) and object-level security (OLS), when the user opens or interacts with an item.

### What information is shared

When you turn on this setting, Fabric sends the following information to Microsoft 365:

| Content type | What's shared |
|---|---|
| Power BI reports | Detailed item context including the report name, description, web address, who has access, workspace, who created and last modified the report, dates of creation and last update, page names, chart titles, and column or measure names |
| Power BI workspace apps | Basic details only: name, web address, who has access, and workspace |
| Power BI dashboards | Basic details only: name, web address, who has access, and workspace |
| Power BI paginated reports (RDL) | Basic details only: name, web address, who has access, and workspace |
| Fabric data agents | Basic details only: name, web address, who has access, and workspace |

Fabric also shares information about how users interact with content when you turn on this setting. For example, Fabric reports which reports a user viewed. Microsoft 365 uses these signals to show recently accessed and recommended Fabric content on Office.com.

For the complete list of shared properties, see [Data shared with Microsoft 365](#data-shared-with-microsoft-365).

> [!NOTE]
> Power BI reports shared using organization-wide ("org-wide") links aren't discoverable in Microsoft 365 experiences (such as search) for users who only have access through those links, even when you enable this setting. Users can still access the report directly through the link, but the report doesn't appear in discovery surfaces unless it's shared using another access method.

### Supported Microsoft 365 experiences

When you turn on this setting, Microsoft 365 uses the shared Power BI metadata in the following experiences:

- **Semantic Index for Microsoft Copilot:** Shared metadata contributes to the [Semantic Index for Microsoft Copilot](/microsoftsearch/semantic-index-for-copilot). The index helps Copilot understand relationships between users and the Power BI items they can access so it can return relevant results.
- **Item attachment menus in Copilot Chat:** Users can search for and attach Power BI reports as context for a Copilot conversation. The attachment menu only shows reports that the signed-in user has permission to view in Power BI.
- **Copilot search:** Copilot uses the shared metadata to help users find relevant Power BI items that they have permission to view.

The following example shows Power BI reports in the **Add content** menu in Copilot Chat. A user can select **Power BI**, search for a report, and attach it as context for the conversation.

:::image type="content" source="media/admin-share-power-bi-metadata-microsoft-365-services/copilot-chat-power-bi-item-attachment.png" alt-text="Screenshot of the Add content menu in Copilot Chat showing Power BI reports that can be attached to a conversation." lightbox="media/admin-share-power-bi-metadata-microsoft-365-services/copilot-chat-power-bi-item-attachment.png":::

The following example shows Copilot search results filtered to Power BI content. Copilot uses the shared metadata, such as item names, types, descriptions, and modification dates, to help the user identify relevant Power BI items.

:::image type="content" source="media/admin-share-power-bi-metadata-microsoft-365-services/copilot-search-power-bi-content.png" alt-text="Screenshot of Copilot search results filtered to Power BI content, including a Power BI app and report." lightbox="media/admin-share-power-bi-metadata-microsoft-365-services/copilot-search-power-bi-content.png":::

### What this setting doesn't control

Turning off this setting doesn't block Fabric content from appearing in Microsoft 365. Users who have access to Fabric content can still take explicit action to use that content in Microsoft 365 products. The following experiences continue to work even when this setting is turned off, because they depend on a user actively doing something:

- **Excel pivot tables connected to Power BI semantic models:** In Excel, users can discover all the Power BI models they have access to and explore that data by using PivotTables and other Excel capabilities. The **Share Fabric data with your Microsoft 365** tenant setting doesn't affect this behavior. Connecting Excel to Power BI models requires Fabric admin approval through a separate tenant setting. For more information, see [Power BI semantic model experience in Excel](/power-bi/collaborate-share/office-integration/service-connect-excel-power-bi-datasets).

- **Link previews in Teams and Outlook:** When a user pastes a link to a Power BI report in a Teams chat or Outlook email, people who have access to that report always see a preview with the report name and other metadata. The **Share Fabric data with your Microsoft 365** tenant setting doesn't affect this behavior. For more information, see [Power BI link previews in Teams](/power-bi/collaborate-share/office-integration/service-teams-link-preview).

- **Fabric data agents in the Microsoft 365 Agent Store:** If your organization publishes Fabric data agents to the Microsoft 365 Agent Store, users with access can chat with that agent in Microsoft 365. The **Share Fabric data with your Microsoft 365** tenant setting doesn't affect this behavior. For more information, see [Use a Fabric data agent in Microsoft 365 Copilot](/fabric/data-science/data-agent-microsoft-365-copilot).

- **Fabric IQ integrations with Microsoft Copilot:** Users can ask Microsoft 365 Copilot questions about Power BI reports and semantic models they have permission to view, or use that data in Copilot Cowork workflows. In Cowork, users can request emails or schedule meetings triggered by the latest metrics, or produce deep analysis that combines Work IQ context (such as emails, Teams chats, and documents) with insights from Power BI data. The **Share Fabric data with your Microsoft 365** tenant setting doesn't affect either experience. Access to these Fabric IQ integrations requires Microsoft 365 admin approval. Microsoft 365 admins can also disable access to the Copilot Cowork agent or the Fabric IQ Cowork plugin for their organization. For more information, see [Fabric IQ in Microsoft 365 Copilot](/fabric/iq/connectors/microsoft-365-copilot-overview).

All of these experiences rely on the user being signed in and having permissions for the content. None of them rely on Fabric sending information to Microsoft 365 in the background.

## Data residency

Fabric and Microsoft 365 are separate cloud services that might be hosted in different geographic regions, even if you purchase them together.

### Cross-geography sharing

If your Fabric tenant's home geography doesn't directly align with your Microsoft 365 primary tenant's geography, Fabric doesn't share data through this setting until a Fabric admin enables cross-geography sharing. Enabling the main **Share Fabric data with your Microsoft 365 services** toggle alone isn't sufficient. The admin must also enable the second toggle, which is a sub-setting for sharing across geographies.

This sub-setting controls only the movement of Fabric item data from your Fabric tenant's home geography to your Microsoft 365 primary tenant's geography for the purposes described in the setting and this article. It doesn't provide consent for Copilot-related processing in Fabric workloads or Microsoft Copilot. Those experiences have separate consent controls.

Cross-geography consent is required even when Fabric and Microsoft 365 are each deployed in their respective default geographies for your location. The products' geographic boundaries aren't necessarily the same. Fabric requires explicit consent for sharing across those boundaries to maintain its compliance status.

For example, if your Fabric tenant's home geography is Brazil and your Microsoft 365 primary tenant's geography is Latin America (LATAM), the geographies don't match. A Fabric admin must enable the second toggle to consent to sharing Fabric item data from the smaller Brazil geography to the broader LATAM geography.

> [!IMPORTANT]
> For sovereign cloud customers, cross-geography consent is always required. Fabric doesn't share data through this setting unless a Fabric admin explicitly enables the second toggle, even when the tenant geographies align.

For instructions, see [How to turn sharing with Microsoft 365 services on and off](#how-to-turn-sharing-with-microsoft-365-services-on-and-off).

### Where is Fabric data stored?

For more information about data storage locations, see [Find your Fabric home region](/power-bi/admin/service-admin-where-is-my-tenant-located) and [Product Availability by Geography](https://powerplatform.microsoft.com/availability-reports/).

### Where is Microsoft 365 data stored?

For more information about data storage for Microsoft 365, see [Where your Microsoft 365 customer data is stored](/microsoft-365/enterprise/o365-data-locations) and [Multi-Geo Capabilities in Microsoft 365](https://www.microsoft.com/microsoft-365/business/multi-geo-capabilities).

## How to turn sharing with Microsoft 365 services on and off

The **Share Fabric data with your Microsoft 365 services** tenant setting is on by default. To change this setting:

1. Go to **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings** > **Share Fabric data with your Microsoft 365 services**.
1. Set the toggle to **Enabled** or **Disabled** as needed.

Changes can take up to 24 hours to take effect.

To allow sharing when your Fabric tenant's home geography and your Microsoft 365 primary tenant's geography don't align, set the second toggle to **Enabled**. Sovereign cloud customers must enable this toggle regardless of geography alignment. Both toggles must be enabled for sharing in these cases. Enabling the second toggle provides consent to move Fabric item data between these geographies for the purposes described in this article, not for Copilot-related processing.

> [!NOTE]
> You can see the second toggle only when the main sharing toggle is enabled.

![Screenshot of Share Fabric data with your Microsoft 365 services tenant setting.](media/admin-share-power-bi-metadata-microsoft-366.png)

## Data shared with Microsoft 365

The following tables show what specific information Fabric sends to Microsoft 365 when sharing is turned on.

**Item details (used for search and discovery in Microsoft 365)**

|Property|What is shared|Example|
|---------|---------|---------|
|TenantID|Microsoft Entra tenant identifier|aaaabbbb-0000-cccc-1111-dddd2222eeee|
|ItemType|Fabric category for the item|Report|
|DisplayName|Display name for the item|Retail Analysis Sample|
|Description|Content description in the service. See [Report settings](/power-bi/create-reports/power-bi-report-settings?tabs=powerbi-desktop) for more detail.|Sample containing retail sales data|
|URL|Content item URL|`https://powerbi-df.analysis-df.windows.net/groups/8b5ac04e-89c1-4fc6-a364-e8411dfd8d17/reports/aaaabbbb-0000-cccc-1111-dddd2222eeee/ReportSection2`|
|ACL|Access Control List (ACL) with permissions and Microsoft Entra user, security group, and distribution list identifiers|`{"accessType": "grant", "id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee", "type": "read"}`|
|WorkspaceName|Workspace name. See [Create a workspace](/power-bi/collaborate-share/service-create-the-new-workspaces).|Retail workspace|
|WorkspaceURL|Link to the workspace in the service|`https://powerbi-df.analysis-df.windows.net/groups/8b5ac04e-89c1-4fc6-a364-e8411dfd8d17`|
|Creator|[Microsoft Entra user principal name (UPN)](/entra/identity/hybrid/connect/plan-connect-userprincipalname) of the person who created the content|user1@fourthcoffee.com|
|CreatedDate|Date the content was created|2011-06-30T23:32:46Z|
|LastModifiedUser|Microsoft Entra UPN of the last person who modified the content|user1@fourthcoffee.com|
|LastModifiedDate|Last modified date for the content|2011-06-30T23:32:46Z|
|PageNames|Display names for pages within the report|Sales Summary, Regional details, Returns|
|ChartTitles|Display names for visuals in the report layout|Regional sales over time|
|FieldNames|Names of columns and measures used in the report|revenue, date, product_category|

**User activity (used to show recently accessed and recommended content on Office.com)**

|Property|What is shared|Example|
|---------|---------|---------|
|LastRefreshDate|Last refresh date for the content|2011-06-30T23:32:46Z|
|UserID|Microsoft Entra UPN of the user who acted on the item|user1@fourthcoffee.com|
|SignalType|The type of action the user took on the content|Viewed|
|ActorID|Microsoft Entra ID of the user who acted on the item|aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee|
|StartTime/EndTime|Date and time the user performed the action|2011-06-30T23:32:46Z|

> [!NOTE]
> Power BI reports shared using organization-wide ("org-wide") links aren't discoverable in Microsoft 365 experiences (such as search) for users who only have access through those links, even when the **Share Fabric data with your Microsoft 365 services** setting is enabled. This behavior is expected: users can still access the report directly via the link, but it doesn't appear in discovery surfaces unless the report is shared via another access method.

## Related content

- [About tenant settings](tenant-settings-index.md)
