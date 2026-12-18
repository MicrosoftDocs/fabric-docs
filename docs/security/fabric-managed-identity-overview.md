---
title: Fabric managed identity overview (preview)
description: Learn about Fabric managed identities, their Fabric-managed credentials, item-level permissions, and governance.
author: msmimart
ms.author: yuturchi
ms.reviewer: yuturchi
ms.topic: concept-article
ms.date: 12/09/2026
ai-usage: ai-assisted

#customer intent: As a data engineer or Fabric admin, I want to understand Fabric managed identities so that I can create and govern them.

---

# Fabric managed identity overview (preview)

A *Fabric managed identity* is a reusable identity stored as a Fabric item.
Fabric manages its credentials. You can create separate identities and control who
can use them through Fabric item permissions.

[!INCLUDE [feature-preview-note](../includes/feature-preview-note.md)]

The identity lives in a workspace, appears in the OneLake catalog, and supports
Fabric sharing, Git integration, and deployment pipelines.

## Compare with workspace identity

Compared with a workspace identity, a Fabric managed identity provides:

* **Separate identity allocation.** Create multiple identities, each with its own
  service principal and resource permissions, rather than sharing one workspace identity.
* **Independent management.** Store identities in a dedicated workspace. Manage and
  deploy them separately from other items.
* **Per-identity access control.** Share
  [identity-use permissions](fabric-managed-identity-permissions.md) without adding
  recipients to the workspace that stores the identity.

For workspace-scoped identity management, see [Workspace identity](workspace-identity.md).

## Key concepts

A Fabric managed identity consists of a Fabric item and its backing Microsoft Entra
application and service principal.

### Microsoft Entra backing

When you create an identity, Fabric creates an application registration and a
service principal in Microsoft Entra ID. Grant the service principal permission
to access the required resources.

Fabric uses federated identity credentials for the backing application. You don't
store or rotate a client secret or certificate.

### Bind and Assume

The **Bind** permission authorizes assigning the identity to an item. The **Assume**
permission authorizes acting as the identity. Sharing selects both permissions by
default; you can clear either or both.

Permissions can also come from workspace roles. For the full model, see
[Fabric managed identity permission model](fabric-managed-identity-permissions.md).

## Set up a managed identity

1. [Create a managed identity](fabric-managed-identity-create.md#create-a-managed-identity).
1. [Share the identity](fabric-managed-identity-create.md#share-a-managed-identity)
   with the people who need access, selecting the permissions they require.
1. [Grant the identity access](fabric-managed-identity-use.md#grant-the-identity-access-to-resources)
   to Fabric items, connections, and data sources.

For naming guidance, see [Choose a name](fabric-managed-identity-create.md#choose-a-name).
For quotas and unsupported scenarios, see [Support and limitations](fabric-managed-identity-support.md).

## Security, administration, and governance of a managed identity

Manage access in Fabric and monitor the identity's backing application in Microsoft
Entra ID.

### Access control

The **Users can create Fabric managed identities (preview)** tenant setting controls
who can create identities. The setting is disabled by default. A tenant admin can
enable it for the organization or selected security groups, with group exclusions.
Users also need the Admin, Member, or Contributor role in the workspace.

An active item creation policy can further restrict creation. Policy rules don't replace these tenant-setting and workspace-role requirements.

Identity permissions come from workspace roles or direct sharing. Sharing doesn't
automatically grant every recipient permission to assume the identity.

> [!WARNING]
> Bind and Assume enable different uses of the identity. Review both permissions
> and the identity's resource access before granting them.

### Restrict identity creation with a policy (preview)

The generic [Allow item creation](../governance/fabric-policies-item-creation.md) policy supports the Fabric managed identity item type. Capacity admins can restrict which security groups can create these identities and in which workspaces on their capacity.

For example, allow a dedicated security group to create Fabric managed identities only in an identity-management workspace. Configure the rule with the Fabric managed identity item type, the group's ID, and the workspace's ID.

Enable **Policies** and create a capacity-scoped policy set. A capacity admin must activate the set before Fabric enforces its rules. For the setup procedure, see [Get started with Fabric policies (preview)](../governance/fabric-policies-get-started.md).

> [!IMPORTANT]
> **Advanced** rules form an allow list: Fabric blocks creation requests that don't match an allow rule. Include rules for other item types and workspaces that must remain available before you activate the policy set.

The policy controls creation, not the **Bind** or **Assume** permissions on an existing identity. Use sharing and workspace roles to manage those permissions.

### Administer managed identities in Fabric

As a Fabric administrator, select **OneLake catalog** > **Govern** >
**Configurations** > **Fabric identities** to manage the tenant's identities.
Select **Managed identities** for Fabric managed identities. This tab lists **Name**,
**Service principal ID**, and **Workspace**.

Open an identity item for its details and permissions. This inventory tab doesn't have
a **State** column. For health information, see
[Recover an unhealthy identity](fabric-managed-identity-support.md#recover-an-unhealthy-identity).

### Review managed identity events in Microsoft Purview Audit

Use [Microsoft Purview Audit](/purview/audit-search) to search for managed identity item lifecycle
activity. The [Fabric audit operation list](../admin/operation-list.md) describes
these operations:

| Operation | Friendly name |
|:---|:---|
| `CreateArtifact` | Create Artifact |
| `UpdateArtifact` | Update Artifact |
| `DeleteArtifact` | Delete Artifact |
| `ArtifactSoftDeleted` | Soft-deleted an item |
| `ArtifactRecovered` | Recovered an item |
| `ReadArtifact` | Read Artifact |

These operations are shared item operations, not identity-specific operation names. Identify the
managed identity item in the event details. When item recovery is enabled,
`ArtifactSoftDeleted` records initial deletion and `DeleteArtifact` records permanent deletion.

### Administer the backing application in Azure

The service principal appears under **Enterprise applications**, and the application
registration appears under **App registrations** in Microsoft Entra ID. Fabric
adds the tags `Microsoft Fabric Identity` and `fabric-FMI-id:<itemId>`, where `<itemId>`
is the Fabric managed identity item's ID. For lookup and activity guidance, see
[Find and monitor the identity in Microsoft Entra ID](fabric-managed-identity-create.md#find-and-monitor-the-identity-in-microsoft-entra-id).

[Application Administrators](/entra/identity/role-based-access-control/permissions-reference#application-administrator)
and users with higher privileges can manage these Entra resources. Grant those
roles only to appropriate administrators.

> [!WARNING]
> Avoid modifying or deleting the backing application or service principal.
> Fabric might revert changes, and deletion makes the identity unhealthy. Supported
> API-permission grants for target resources are separate from changes to
> Fabric-managed configuration.

To review activity, open **Microsoft Entra ID** > **Enterprise applications** in
the Azure portal, then select **Audit logs** or **Sign-in logs**.

If the application or service principal is deleted, follow
[Recover an unhealthy identity](fabric-managed-identity-support.md#recover-an-unhealthy-identity).
That section explains the detection and recovery windows for a Fabric managed identity.

## Related content

* [Workspace identity](workspace-identity.md).
* [Fabric managed identity permission model](fabric-managed-identity-permissions.md).
* [Create and manage a Fabric managed identity](fabric-managed-identity-create.md).
* [Grant a Fabric managed identity access to resources](fabric-managed-identity-use.md).
* [Support and limitations](fabric-managed-identity-support.md).
