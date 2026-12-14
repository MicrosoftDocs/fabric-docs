---
title: Service principal support in Data Factory
description: Learn how to use service principals to authenticate to data sources and refresh Dataflow Gen2, including required permissions and limitations.
ms.reviewer: makromer
ms.topic: concept-article
ms.date: 10/23/2026
ms.custom: configuration, sfi-image-nochange
ai-usage: ai-assisted
---

# Service principal support in Data Factory

A Microsoft Entra service principal (SPN) is a security identity that's based on applications. Service principals help you connect to data safely, without using a user identity. To learn more about service principals in general, see [Application and service principal objects in Microsoft Entra ID](/entra/identity-platform/app-objects-and-service-principals).

In Microsoft Fabric, you can use service principals for two separate scenarios:

- **Authenticate to a data source.** Use service principal credentials in a connection for a supported connector. This authentication method works with semantic models and dataflows (both Dataflow Gen1 and Dataflow Gen2), including supported on-premises and virtual network data gateway connections. The following example connects to Azure Data Lake Storage Gen2.
- **Trigger a Dataflow Gen2 refresh.** Use a service principal to call Fabric REST APIs for a Dataflow Gen2 with CI/CD and Git integration. See [Refresh Dataflow Gen2 by using a service principal](#refresh-dataflow-gen2-by-using-a-service-principal) for permissions and limitations.

The identity that triggers a refresh is separate from the credentials stored in the dataflow's connections. Configuring service principal authentication on a connection doesn't automatically grant that service principal permission to refresh the dataflow or use other connections.

## Supported data sources

For data-source authentication, the SPN authentication type currently supports these data sources:

* Azure Data Lake Storage
* Azure Data Lake Storage Gen2
* Azure Blob Storage
* Azure Synapse Analytics
* Azure SQL Database
* Dataverse
* Web

> [!NOTE]
>
> Service principal authentication isn't supported for SQL data sources that use Direct Query in datasets.

## Prerequisites

1. Create a service principal [using Azure](/entra/identity-platform/howto-create-service-principal-portal).

1. Give the application permission to read data from your data source. For example, if you're using a data lake, make sure the application has [storage blob data reader](/azure/role-based-access-control/built-in-roles#storage-blob-data-reader) access.

## Connect to your data using service principal in Dataflow Gen2

1. Go to [Fabric](https://app.fabric.microsoft.com/?pbi_source=learn-data-factory-service-principals).

1. Create a new Dataflow Gen2 or edit an existing one where you'd like to add the data source.

1. Select the data source to authenticate using SPN. In this example, you're connecting to an Azure Data Lake Storage Gen2 account.

1. Fill in the data source **URL** and select **Create new connection**.

1. Change **Authentication kind** to **Service principal**.

   :::image type="content" source="media/service-principals/set-authentication-kind.png" alt-text="Screenshot of the Connect to data source window with the authentication kind set to Service principal." lightbox="media/service-principals/set-authentication-kind.png":::

1. Fill in the **Tenant ID** in the connection settings. You can find the tenant ID in Azure where the SPN was created.

   :::image type="content" source="media/service-principals/azure-tenant-id.png" alt-text="Screenshot emphasizing where to find the tenant ID in Azure." lightbox="media/service-principals/azure-tenant-id.png":::

1. Fill in the **Service principal client ID** in the connection settings. You can find the client ID in Azure where the SPN was created.

   :::image type="content" source="media/service-principals/azure-client-id.png" alt-text="Screenshot emphasizing where to find the client ID in Azure." lightbox="media/service-principals/azure-client-id.png":::

1. Fill in the **Service principal key** in the connection settings. You can find the service principal key in Azure where the SPN was created.

   :::image type="content" source="media/service-principals/service-principal-key.png" alt-text="Screenshot emphasizing where to find the service principal key in Azure." lightbox="media/service-principals/service-principal-key.png":::

1. Select **Next** in the connection settings to authenticate to the data source.

## Refresh Dataflow Gen2 by using a service principal

Dataflow Gen2 with CI/CD and Git integration supports service principal-triggered refresh through Fabric REST APIs. You don't need to use a pipeline as a workaround for direct API refresh. You can also orchestrate refreshes with a pipeline's [Dataflow activity](dataflow-activity.md).

### Required permissions

Before triggering a refresh, configure each of the following permissions. Workspace access and connection access are separate requirements.

| Resource | Required configuration |
|---|---|
| Fabric tenant | Enable [Service principals can call Fabric public APIs](../admin/service-admin-portal-developer.md#service-principals-can-call-fabric-public-apis). If the setting is restricted to security groups, include the service principal in an allowed group. |
| Workspace containing the dataflow | Assign the service principal the **Member** or **Admin** workspace role. Access to a pipeline's workspace alone isn't sufficient if the dataflow is in another workspace. See [Give users access to workspaces](../fundamentals/give-access-workspaces.md). |
| Connections used by the dataflow | Grant the service principal at least the **User** role on every connection used by the dataflow, including source and destination connections. This permission allows the refresh to use the connection's stored credentials. Workspace membership doesn't grant connection access. |
| Data sources and destinations | Ensure the credentials configured on each connection are valid and have the required read or write permissions on the underlying resource. Sharing a connection doesn't add permissions to that resource. |

To grant access to connection credentials, open **Settings** > **Manage connections and gateways** in Fabric. For each connection used by the dataflow, select **Manage users**, add the service principal, select the **User** role, and select **Share**. A connection owner or someone with permission to share the connection must grant this access. For details, see [Add users to a data source](data-source-management.md#add-users-to-a-data-source).

You can also grant connection access by using the [Add Connection Role Assignment API](/rest/api/fabric/core/connections/add-connection-role-assignment). Set `principal.type` to `ServicePrincipal`, `principal.id` to the service principal's object ID (not the application client ID), and `role` to `User`.

Apply these permissions to the identity that executes the dataflow refresh, whether the refresh is started directly or through a pipeline. Permission to start a pipeline doesn't replace permission to access the dataflow's workspace and connections.

### Trigger and monitor the refresh

Use an application access token for the service principal to call the Dataflow Gen2 execute API. For token acquisition and a request example, see [Refresh by using a service principal](dataflow-gen2-public-apis.md#refresh-by-using-a-service-principal).

A `202 Accepted` response means that the request was accepted, not that the refresh completed successfully. Monitor the job status and review the dataflow's [refresh history](dataflows-gen2-monitor.md). If the run fails with a credentials or authorization error, check the executing service principal's access to every connection, as well as the validity and resource permissions of the stored credentials. The same connection-access requirement applies when a different user refreshes a dataflow.

### Refresh limitations

- This refresh support applies to **Dataflow Gen2 with CI/CD and Git integration**. It doesn't change the API capabilities of Dataflow Gen1 or Dataflow Gen2 without CI/CD support.
- **Fast copy isn't supported for service principal-triggered refreshes.** Fast copy is disabled for these runs, which use standard compute instead. Don't enable **Require fast copy** for queries that you intend to refresh by using a service principal. See [Fast copy limitations](dataflows-gen2-fast-copy.md#known-limitations).
- **Gateway version:** Service principal-triggered refresh through an on-premises data gateway requires the September 2026 release (version **3000.334**) or later. If you experience issues with an on-premises data gateway, [update it to the latest version](#troubleshoot-gateway-based-refresh). Support for service principal authentication on a gateway connection alone doesn't establish support for service principal-triggered refresh.
- Connection access isn't guaranteed by a successful API request. Missing connection permissions can cause the refresh to fail after the request is accepted. Grant access before starting the refresh and use refresh history to investigate failures.

### Troubleshoot gateway-based refresh

If a service principal-triggered refresh fails and the dataflow uses an on-premises data gateway, make sure the gateway is updated to the latest version:

1. Check that the installed gateway version is **3000.334 (September 2026)** or later.
1. Ask your gateway administrator to [update the on-premises data gateway](/data-integration/gateway/service-gateway-update).
1. If you use a gateway cluster, update every member to the same latest version by following the cluster update guidance. Different versions across members can cause intermittent refresh failures.
1. Retry the refresh and review the dataflow's [refresh history](dataflows-gen2-monitor.md) for the result and error details.

Updating the gateway doesn't grant permissions. If the refresh still fails with a credentials or authorization error, confirm that the service principal has access to the dataflow's workspace and all required connections, as described in [Required permissions](#required-permissions).
