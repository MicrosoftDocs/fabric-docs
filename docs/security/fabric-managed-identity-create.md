---
title: Create and manage a Fabric managed identity (preview)
description: Create, update, share, delete, and restore a Fabric managed identity in the Fabric portal or with REST APIs.
author: msmimart
ms.author: yuturchi
ms.reviewer: yuturchi
ms.topic: how-to
ms.date: 12/09/2026
ai-usage: ai-assisted

#customer intent: As a data engineer, I want to create and share a Fabric managed identity so that I can manage its permissions and resource access independently of personal accounts.

---

# Create and manage a Fabric managed identity (preview)

Create a Fabric managed identity in a workspace, and then configure its permissions.

[!INCLUDE [feature-preview-note](../includes/feature-preview-note.md)]

## Prerequisites

* The **Users can create Fabric managed identities (preview)** tenant setting is enabled for your account. See [Access control](fabric-managed-identity-overview.md#access-control).
* You have the Admin, Member, or Contributor role in the workspace.
* Any active **Allow item creation** policy on the capacity permits you to create a Fabric managed identity in the target workspace. See [Restrict identity creation with a policy (preview)](fabric-managed-identity-overview.md#restrict-identity-creation-with-a-policy-preview).
* The tenant and workspace are below their identity and item limits. See [Support and limitations](fabric-managed-identity-support.md#considerations-and-limitations).

## Create a managed identity

1. Sign in to the [Microsoft Fabric portal](https://app.fabric.microsoft.com).
1. Select **Workspaces**, and open the workspace.
1. Select **New item** > **Managed identity**.
1. Enter a name and, optionally, a description.
1. Select **Create**.

Fabric provisions the identity's application registration and service principal in Microsoft Entra ID. The managed identity item page shows the application ID as **App ID**.

To create an identity programmatically, use the Create Managed Identity API.

Sample request:

```http
POST https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/managedIdentities
Content-Type: application/json
```

Sample request body:

```json
{
  "displayName": "Finance Nightly Load",
  "description": "Identity for nightly finance reporting."
}
```

Sample response (`201 Created`):

```json
{
  "displayName": "Finance Nightly Load",
  "description": "Identity for nightly finance reporting.",
  "type": "ManagedIdentity",
  "workspaceId": "cfafbeb1-8037-4d0c-896e-a46fb27ff229",
  "id": "5b218778-e7a5-4d73-8187-f10824047715"
}
```

Creation can instead return `202 Accepted` while provisioning continues:

```http
HTTP/1.1 202 Accepted
Location: https://api.fabric.microsoft.com/v1/operations/0acd697c-1550-43cd-b998-91bfbfbd47c6
x-ms-operation-id: 0acd697c-1550-43cd-b998-91bfbfbd47c6
Retry-After: 30
```

Follow the `Location` URL and honor `Retry-After` to check provisioning progress. See
[Long-running operations](/rest/api/fabric/articles/long-running-operation) for the polling procedure.

### Choose a name

Names can contain up to 120 characters. The backing Microsoft Entra application
uses the Fabric item name exactly, including casing, spaces, punctuation, symbols,
and Unicode characters. Fabric adds no prefix or suffix.

Use a naming convention that identifies the owning team and purpose, such as
`Finance Nightly Load`. The name also appears among the applications in Microsoft
Entra ID.

## Update a managed identity

To update identity properties programmatically, use the Update Managed Identity API.

Replace `{workspaceId}` and `{managedIdentityId}` with your workspace ID and managed
identity item ID.

Sample request:

```http
PATCH https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/managedIdentities/{managedIdentityId}
Content-Type: application/json
```

Sample request body:

```json
{
  "displayName": "Finance Reporting",
  "description": "Identity for finance reporting."
}
```

Sample response (`200 OK`):

```json
{
  "displayName": "Finance Reporting",
  "description": "Identity for finance reporting.",
  "type": "ManagedIdentity",
  "workspaceId": "cfafbeb1-8037-4d0c-896e-a46fb27ff229",
  "id": "5b218778-e7a5-4d73-8187-f10824047715"
}
```

## View identity details

Open the managed identity item from its workspace. The item page shows the identity's name and **App ID** at the top. Use the copy icon beside **App ID** to copy the Microsoft Entra application ID.

* **Share** and **Manage permissions** control access to the identity.
* **Get started** provides setup guidance.
* **Items bound to this identity** lists items with **Name**, **Type**, and **Workspace** columns. Use **Filter by keyword**, **Type**, or **Workspace** to find items in the list.

If the identity becomes unhealthy, Fabric displays a warning on this page. See [Recover an unhealthy identity](fabric-managed-identity-support.md#recover-an-unhealthy-identity).

For programmatic details, use the Get Managed Identity API. Its `properties` object contains `applicationId`, `servicePrincipalId`, and `entraState`. Use `servicePrincipalId` to identify the service principal when [granting resource access](fabric-managed-identity-use.md#grant-the-identity-access-to-resources). Don't confuse the service principal object ID with the application ID.

To find identities in a workspace, use the List Managed Identities API.

Sample request:

```http
GET https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/managedIdentities
```

Sample response (`200 OK`):

```json
{
  "value": [
    {
      "displayName": "Finance Reporting",
      "description": "Identity for finance reporting.",
      "type": "ManagedIdentity",
      "workspaceId": "cfafbeb1-8037-4d0c-896e-a46fb27ff229",
      "id": "5b218778-e7a5-4d73-8187-f10824047715",
      "properties": {
        "applicationId": "8e1b0f84-2c3a-4ad6-9c1f-22d6e7a3b1b9",
        "servicePrincipalId": "5ad2bb39-0a5c-4c83-9b81-95b7e2d3c4f7",
        "entraState": "Healthy"
      }
    }
  ]
}
```

For paginated results, see [Pagination](/rest/api/fabric/articles/pagination).

### Find and monitor the identity in Microsoft Entra ID

For programmatic correlation, use identifiers rather than the name alone. Fabric
tags the backing application with `Microsoft Fabric Identity` and
`fabric-FMI-id:<itemId>`, where `<itemId>` is the Fabric managed identity item's ID,
not the service principal object ID.

Use **App ID** from the identity page to [find the enterprise application in Microsoft Entra ID](/entra/identity/enterprise-apps/view-applications-portal#select-viewing-options). To read the backing application's identifiers and `tags` programmatically, use [Get application in Microsoft Graph](/graph/api/application-get) with the application ID and select the properties you need.

Tags identify the application; they aren't audit events. To investigate application changes and authentication activity, see [Access activity logs in Microsoft Entra ID](/entra/identity/monitoring-health/howto-access-activity-logs). Use the application and service principal identifiers to correlate the records, and review the log-specific filters and access requirements in that guidance.

## Share a managed identity

Select the identity permissions that recipients need.

1. Open the managed identity item.
1. Select **Share**.
1. Enter the users or security groups.
1. Review **Bind** and **Assume**, which are selected by default. Clear either or
   both to change the permissions granted.
1. Select **Grant**.

The **Bind** permission authorizes assigning the identity to an item. The **Assume**
permission authorizes acting as the identity.
Recipients might also have permissions through workspace roles. For the full
access model, see
[Fabric managed identity permission model](fabric-managed-identity-permissions.md).

> [!WARNING]
> Sharing can authorize use of the identity's resource permissions. Review the
> selected permissions and the identity's resource access before granting access.

## Delete a managed identity

> [!CAUTION]
> Deleting an identity stops Fabric from issuing tokens for it. Review
> **Items bound to this identity** before you delete it.

1. In the workspace, find the managed identity.
1. Select **More options** > **Delete**.
1. Confirm the deletion.

To delete an identity programmatically, use the Delete Managed Identity API.

Sample request:

```http
DELETE https://api.fabric.microsoft.com/v1/workspaces/{workspaceId}/managedIdentities/{managedIdentityId}
```

Sample response (no response body):

```http
HTTP/1.1 200 OK
```

Fabric managed identities use the **Fabric Item Recovery** tenant setting. For tenants without an explicit setting, Fabric enables recovery with a three-day retention period. Administrators can set retention from 3 to 90 days or disable recovery. Fabric preserves existing settings that administrators explicitly configured.

Check the setting before deleting an identity. If recovery is disabled, Fabric permanently deletes the identity instead of retaining it for recovery. See [Item soft-delete and recovery](../admin/retention-recovery.md#item-soft-delete-and-recovery).

When recovery is enabled, Fabric soft-deletes the identity for the configured retention period. During this period:

* Fabric stops issuing tokens for the identity.
* The backing Microsoft Entra application and service principal remain in place.

After retention expires, Fabric permanently deletes the identity and its backing
application registration and service principal. They can't be recovered through
Fabric.

## Restore a deleted managed identity

You can restore an identity only if Fabric retained it under the **Fabric Item Recovery** setting and its retention period hasn't expired. You can't restore an identity that Fabric permanently deleted, including one deleted while recovery was disabled.

You need the Contributor, Member, or Admin role in the workspace that contains the
deleted identity. See [Permissions for item recovery and deletion](../admin/retention-recovery.md#permissions-for-item-recovery-and-deletion).

1. Open the workspace that contained the identity.
1. Select **Recycle bin**.
1. Select the identity, and then select **Restore**.

Fabric restores the identity and resumes token issuance. Its Microsoft Entra application
ID and service principal object ID stay the same. Existing permissions granted to that
principal on items, connections, and data sources still apply. Recovery doesn't recreate
separately revoked permissions or restore deleted resources.

This procedure restores a Fabric item, not an application deleted directly in
Microsoft Entra ID. For that case, see
[Recover an unhealthy identity](fabric-managed-identity-support.md#recover-an-unhealthy-identity).

## Related content

* [Fabric managed identity overview](fabric-managed-identity-overview.md).
* [Grant a Fabric managed identity access to resources](fabric-managed-identity-use.md).
* [Support and limitations](fabric-managed-identity-support.md).
