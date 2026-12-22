---
title: Grant a Fabric managed identity access to resources (preview)
description: Grant a Fabric managed identity access to Fabric items, connections, Azure Storage, Azure Key Vault, and other resources.
author: msmimart
ms.author: yuturchi
ms.reviewer: yuturchi
ms.topic: how-to
ms.date: 12/09/2026
ai-usage: ai-assisted

#customer intent: As a data engineer, I want to grant a Fabric managed identity access to resources so that I control which resources the identity can access.

---

# Grant a Fabric managed identity access to resources (preview)

Grant a Fabric managed identity access to Fabric items, connections, and data sources.

[!INCLUDE [feature-preview-note](../includes/feature-preview-note.md)]

## Prerequisites

* A healthy [Fabric managed identity](fabric-managed-identity-create.md). See
  [Recover an unhealthy identity](fabric-managed-identity-support.md#recover-an-unhealthy-identity).
* Permission to grant the required access on each target resource.

## Grant the identity access to resources

Use the service principal's object ID or application ID from
[View identity details](fabric-managed-identity-create.md#view-identity-details)
to identify the recipient of permission grants.

### Grant access to Fabric items and workspaces

Share each required item with the identity, or assign the identity an appropriate
[workspace role](../fundamentals/roles-workspaces.md). Grant only the permissions
the identity requires.

### Grant access to connections

Share each required connection with the Fabric managed identity through the
connection's user-management experience. Grant permission to use the connection,
not broader permissions unless required.

Connection access and connection authentication are different. Sharing a connection
with the identity doesn't change how the connection authenticates. The connection
authenticates to the data source with its configured credentials. Fabric managed
identity isn't supported as a connection authentication method.

See [Add users to a data source](../data-factory/data-source-management.md#add-users-to-a-data-source)
for the connection-sharing procedure.

### Grant access to Azure Data Lake Storage Gen2 or Blob Storage

Assign an Azure data-access role to the identity's service principal at the required
storage-account or container scope.

1. In the Azure portal, open the resource at the required scope:
   * For access to one container, open the storage account, select **Containers**,
     and then open the target container.
   * Open the storage account itself only when the workload needs account-wide access.
1. Select **Access control (IAM)** > **Add** > **Add role assignment**.
1. Select **Storage Blob Data Reader** for read access or
   **Storage Blob Data Contributor** when write access is required.
1. Under **Members**, select **User, group, or service principal**, and find the
   identity by name or object ID.
1. Select **Review + assign**.

For role details, see [Azure built-in roles for storage](/azure/role-based-access-control/built-in-roles#storage).

### Grant access to Azure Key Vault

For a vault using Azure role-based access control:

1. Open the key vault in the Azure portal.
1. Select **Access control (IAM)** > **Add** > **Add role assignment**.
1. Select the required role, such as **Key Vault Secrets User** for reading secrets.
1. Under **Members**, select **User, group, or service principal**, and find the
   identity.
1. Select **Review + assign**.

For a vault using access policies, add an access policy for the identity's service
principal instead.

### Grant access to other resources

For resources that support Microsoft Entra authentication, use the resource's
authorization mechanism. Examples include Azure role assignments, database roles,
and resource-specific access policies.

## Manage identities with the REST APIs

For REST samples that create, get, list, update, and delete managed identities, see
[Create and manage a Fabric managed identity](fabric-managed-identity-create.md).
Service-principal API access requires the
**Service principals can call Fabric public APIs** tenant setting. See
[Developer tenant settings](../admin/service-admin-portal-developer.md).

## Related content

* [Create and manage a Fabric managed identity](fabric-managed-identity-create.md).
* [Fabric managed identity permission model](fabric-managed-identity-permissions.md).
* [Support and limitations](fabric-managed-identity-support.md).
