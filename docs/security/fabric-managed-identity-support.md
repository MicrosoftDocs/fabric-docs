---
title: Fabric managed identity support and limitations (preview)
description: Check Fabric managed identity region availability, health, unsupported scenarios, quotas, and recovery considerations.
author: msmimart
ms.author: yuturchi
ms.reviewer: yuturchi
ms.topic: overview
ms.custom: references_regions
ms.date: 12/10/2026
ai-usage: ai-assisted

#customer intent: As a data engineer, I want to understand Fabric managed identity support and limitations so that I can plan around them.

---

# Fabric managed identity support and limitations (preview)

This article describes Fabric managed identity region availability, health, unsupported
scenarios, and limitations.

[!INCLUDE [feature-preview-note](../includes/feature-preview-note.md)]

## Region availability

Fabric managed identities are available in workspaces whose capacity is in one of the
following regions:

| Geography | Regions |
|:---|:---|
| Americas | Brazil South, Canada East, Central US, Mexico Central, North Central US, West US 2, West US 3 |
| Europe | France Central, France South, Germany North, Italy North, Norway East, Norway West, Poland Central, Spain Central, Sweden Central, Switzerland North, Switzerland West, UK West |
| Middle East | UAE North |
| Africa | South Africa North, South Africa West |
| Asia Pacific | Australia East, Australia Southeast, Central India, East Asia, Indonesia Central, Japan East, Japan West, Korea Central, Malaysia West, New Zealand North, South India, Southeast Asia, Taiwan North, Taiwan Northwest |

Fabric managed identities aren't available in sovereign clouds. For Fabric workload
availability by region, see [Fabric region availability](../admin/region-availability.md).

## Recover an unhealthy identity

Avoid modifying or deleting the Microsoft Entra application or service principal
that backs a Fabric managed identity.

Deleting either one makes the Fabric managed identity *unhealthy* within 24 hours.
Fabric displays a warning on the managed identity item page.

To check health programmatically, call the Get Managed Identity API and inspect
`properties.entraState`. The documented values are `Healthy` and
`Unhealthy`. Callers need Read permission on the identity, and clients must tolerate
additional state values.

After you restore the deleted application or service principal in Microsoft Entra ID,
the identity returns to a healthy state within 24 hours.

For recovery requirements and steps, see
[Recover from deletions in Microsoft Entra ID](/entra/architecture/recover-from-deletions)
and [Restore a deleted enterprise application](/entra/identity/enterprise-apps/restore-application).
Recovery depends on whether the deleted application or service principal is still restorable.

This process is separate from
[restoring a deleted Fabric managed identity item](fabric-managed-identity-create.md#restore-a-deleted-managed-identity).
Returning to a healthy state doesn't mean that previous resource permissions are restored.

## Unsupported scenarios

* **Connection authentication.** You can't select a Fabric managed identity as a
  connection's authentication method. Where supported, use
  [workspace identity authentication](workspace-identity-authenticate.md) instead.
* **Trusted workspace access.** Use a
  [workspace identity](security-trusted-workspace-access.md) for trusted workspace
  access to firewall-enabled storage accounts.

## Considerations and limitations

* You can create a Fabric managed identity in **My workspace**.
* The default tenant limit is 10,000 Fabric identities, including workspace
  identities. A Fabric admin can configure the
  [tenant identity limit](../admin/service-admin-portal-developer.md#define-maximum-number-of-fabric-identities-in-a-tenant),
  subject to [Microsoft Entra service limits](/entra/identity/users/directory-service-limits-restrictions).
* Fabric managed identities count toward the
  [workspace item limit](../admin/portal-workspaces.md#workspace-item-limits).
* An identity name can contain up to 120 characters. See
  [Choose a name](fabric-managed-identity-create.md#choose-a-name).
* Recovery depends on the **Fabric Item Recovery** tenant setting. The default is three days for tenants without an explicit setting; administrators can configure 3 to 90 days or disable recovery. Fabric preserves explicitly configured settings. See [Item soft-delete and recovery](../admin/retention-recovery.md#item-soft-delete-and-recovery).
* You can restore an identity only while Fabric retains it. See
  [Restore a deleted managed identity](fabric-managed-identity-create.md#restore-a-deleted-managed-identity)
  for the recovery procedure.

## Related content

* [Fabric managed identity overview](fabric-managed-identity-overview.md).
* [Create and manage a Fabric managed identity](fabric-managed-identity-create.md).
* [Grant a Fabric managed identity access to resources](fabric-managed-identity-use.md).
