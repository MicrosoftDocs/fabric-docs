---
title: "Use Microsoft Entra B2B with Fabric planning"
description: "Learn how Microsoft Entra B2B supports external guest access to Plan items in Microsoft Fabric."
ms.date: 11/27/2026
ms.topic: concept-article
---

# Use Microsoft Entra B2B with Fabric planning

Microsoft Entra Business-to-Business (B2B) enables organizations to collaborate with external users through guest identities managed in Microsoft Entra.

:::image type="content" source="media/microsoft-entra-b2b/microsoft-entra-b2b-guest-access.png" alt-text="Infographic showing how Microsoft Entra B2B enables external partners to collaborate on Plan items." lightbox="media/microsoft-entra-b2b/microsoft-entra-b2b-guest-access.png":::

The infographic highlights these Microsoft Entra B2B capabilities:

- Allow guest users to access and collaborate on Plan items alongside internal users.
- Use B2B guest access instead of provisioning internal accounts for external partners.
- Support planning across organizational boundaries, including joint ventures, external finance teams, consulting engagements, and group consolidations.

## Prerequisite for SQL-backed plans

This prerequisite applies only when plan metadata is stored in a SQL database in Fabric. Plans that use [OneLake as the application database](onelake-enablement-tenant-setting.md) don't have a SQL application database in which to run this statement.

The workspace administrator in the host tenant must run the following statement in the application database, replacing **guest_user_email** with the guest user's email address.

```sql
CREATE USER [guest_user_email] FROM EXTERNAL PROVIDER;
```

After the guest user is provisioned, try creating the plan again.

## Guest access in Fabric planning

In Fabric planning, external partners are represented as guest users in the organization's Microsoft Entra tenant. Administrators can manage these identities through their existing identity and governance processes.

Access to a Plan item is governed by the permissions assigned to the guest user and the organization's applicable access settings. Grant only the permissions required for the partner's planning responsibilities.

For more information, see [What is Microsoft Entra B2B collaboration?](/entra/external-id/what-is-b2b).

## Manage external user access

Invite external partners as guest users through your organization's Microsoft Entra processes. Before providing access to a Plan item, review the permissions assigned to each guest user and confirm that they meet the partner's planning responsibilities.

For more information, see:

- [Microsoft Entra B2B collaboration](/entra/external-id/what-is-b2b)
- [Add and manage B2B collaboration users in the Microsoft Entra admin center](/entra/external-id/add-users-administrator)
