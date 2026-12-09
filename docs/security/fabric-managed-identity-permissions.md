---
title: Fabric managed identity permission model (preview)
description: Learn how item permissions and workspace roles control access to Fabric managed identities, and how to select Bind and Assume permissions when sharing.
author: msmimart
ms.author: yuturchi
ms.reviewer: yuturchi
ms.topic: concept-article
ms.date: 12/09/2026
ai-usage: ai-assisted

#customer intent: As a workspace admin, I want to understand Fabric managed identity permissions so that I can grant only the access each user needs.

---

# Fabric managed identity permission model (preview)

A Fabric managed identity uses Fabric item permissions for management and identity use. Users receive permissions through workspace roles or direct sharing.

[!INCLUDE [feature-preview-note](../includes/feature-preview-note.md)]

## Item permissions

Permissions on the identity are separate from the resource permissions granted to its service principal.

| Permission | Operations |
|:---|:---|
| **Read** | View the identity's metadata, state, and usage. |
| **Write** | Edit metadata or delete the identity. |
| **ReShare** | Grant others access to the identity. |
| **Bind** | Assign the identity to an item. |
| **Assume** | Act as the identity. |

### Select permissions when sharing

Fabric selects **Bind** and **Assume** by default.

Clearing a selection doesn't remove permissions granted through workspace roles or other existing grants. Sharing an identity doesn't add the recipient to its workspace.

For the procedure, see [Share a managed identity](fabric-managed-identity-create.md#share-a-managed-identity).

## Workspace roles

Workspace roles grant the following permissions on identities in that workspace.

| Capability | Admin | Member | Contributor | Viewer |
|:---|:---:|:---:|:---:|:---:|
| Create an identity | Yes | Yes | Yes | No |
| View an identity | Yes | Yes | Yes | Yes |
| Modify an identity | Yes | Yes | Yes | No |
| Delete an identity | Yes | Yes | Yes | No |
| Bind an identity | Yes | Yes | Yes | No |
| Assume an identity | Yes | Yes | Yes | No |
| Share an identity | Yes | Yes | Yes | No |

To restore a soft-deleted identity, you need the Contributor, Member, or Admin role in its workspace. Item-level Write permission alone isn't sufficient. See [Permissions for item recovery and deletion](../admin/retention-recovery.md#permissions-for-item-recovery-and-deletion).

To create an identity, you also need the [Users can create Fabric managed identities (preview)](fabric-managed-identity-overview.md#access-control) tenant setting to include the user.

An active **Allow item creation** policy can restrict creation even when you have the required workspace role. See [Restrict identity creation with a policy (preview)](fabric-managed-identity-overview.md#restrict-identity-creation-with-a-policy-preview).

To view the tenant-wide identity inventory, you need the Fabric administrator role. See [Administer managed identities in Fabric](fabric-managed-identity-overview.md#administer-managed-identities-in-fabric).

## Security considerations

Bind and Assume authorize different uses of the identity. Review both permissions
alongside the resource permissions held by the identity.

Granting Assume allows the recipient to act with the identity's resource permissions,
including access outside Fabric. Sharing without Assume doesn't itself grant that
permission.

* Grant only the permissions each recipient needs.
* Prefer security groups when they make access easier to manage and review.
* Grant the identity only the resource permissions its workloads require.
* Use separate identities for development and production.
* Review identity usage in Fabric and Microsoft Purview Audit.

## Related content

* [Fabric managed identity overview](fabric-managed-identity-overview.md).
* [Create and manage a Fabric managed identity](fabric-managed-identity-create.md).
* [Grant a Fabric managed identity access to resources](fabric-managed-identity-use.md).
* [Microsoft Fabric permission model](permission-model.md).
