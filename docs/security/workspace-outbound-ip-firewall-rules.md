---
title: Create an allow list using outbound IP firewall rules (preview)
description: Learn how to allow outbound connections from an outbound access protected Fabric workspace to specific FQDNs or IPv4 addresses.
ms.topic: how-to
ms.date: 12/09/2026
ai-usage: ai-assisted
---

# Create an allow list using IPs or FQDNs (preview)

When workspace outbound access protection is enabled, all outbound connections
from the workspace are blocked by default. Outbound IP firewall rules let
workspace admins allow outbound connections from supported Spark-based workloads to
specific external destinations, identified by a fully qualified domain name (FQDN)
or IPv4 address and one or more ports, without turning off outbound access protection.

> [!IMPORTANT]
> This feature is in preview.

## Prerequisites

- A Fabric tenant administrator has enabled the tenant setting
  **Configure workspace-level outbound network rules**.
- Outbound access protection is enabled on the workspace. See
  [Enable workspace outbound access protection](workspace-outbound-access-protection-set-up.md).
- The workspace is assigned to a Fabric capacity (F SKU). Trial capacities
  aren't supported.
- To create, update, or delete rules, you need the **Admin** role in the
  workspace. To view rules, you need the **Viewer** role or higher.
  Service principals and managed identities are supported.

## How outbound IP firewall rules work

With workspace outbound access protection enabled, workspace admins can allow
supported Spark-based workloads to connect to specific public destinations. Each rule
specifies an FQDN or IPv4 address and one or more ports.

For FQDN rules, Fabric resolves the domain name to IP addresses and allows connections
to those addresses on the configured ports. Fabric periodically checks for DNS changes
and updates the allowed IP addresses.

### FQDN rules are enforced at the IP level

> [!IMPORTANT]
> FQDN rules are enforced at the IP level, not the hostname level. Other hostnames
> that resolve to the same IP addresses are also accessible on the configured ports.

### Consider tenant boundaries for shared endpoints

> [!IMPORTANT]
> Outbound IP firewall rules control which destinations your workspace can
> connect to, but they don't restrict access to a specific tenant or account at
> those destinations. If you allow a shared, multitenant endpoint, such as
> `login.microsoftonline.com`, workloads can connect to that endpoint for
> tenants both inside and outside your organization.

### Choose the right way to allow outbound access

Use outbound IP firewall rules for destinations that accept inbound connections over
the public internet, such as public package repositories.

For destinations that support managed private endpoints, use
[managed private endpoints](security-managed-private-endpoints-overview.md) instead to connect privately.

## Create rules

- To create one rule, use [Create Outbound IP Firewall Rule](/rest/api/fabric/core/workspaces/create-outbound-ip-firewall-rule).
- To create several rules in one request, use
  [Create Outbound IP Firewall Rules](/rest/api/fabric/core/workspaces/create-outbound-ip-firewall-rules). Bulk creation is atomic: if any
  rule in the request is invalid, duplicates another rule in the request, or
  conflicts with an existing rule, the whole request fails and no rules are
  created. After creation succeeds, check the status of each rule.

Each FQDN must resolve to an IPv4 address when you create the rule.

## View, update, and delete rules

- [List Outbound IP Firewall Rules](/rest/api/fabric/core/workspaces/list-outbound-ip-firewall-rules) returns all rules in the workspace.
- [Get Outbound IP Firewall Rule](/rest/api/fabric/core/workspaces/get-outbound-ip-firewall-rule) returns one rule.
- [Update Outbound IP Firewall Rule](/rest/api/fabric/core/workspaces/update-outbound-ip-firewall-rule) changes a rule's host or ports.
  To confirm that the change is enforced, check that the rule's status is
  `Active`.
- [Delete Outbound IP Firewall Rule](/rest/api/fabric/core/workspaces/delete-outbound-ip-firewall-rule) removes a rule.

> [!IMPORTANT]
> Network access isn't revoked as soon as the delete request succeeds. The
> rule shows the `Deleting` status until it's removed from the workspace
> network, and then it no longer appears in the list. You can't create a new
> rule for the same host until deletion completes.

## Rule creation and enforcement are separate

A successful create or update request means the rule was saved, not that it's
enforced. Enforcement happens in the background, and each rule is enforced
independently.

| Status | Meaning |
|---|---|
| `Pending` | The rule was saved and enforcement is in progress. A rule also returns to `Pending` after it's updated. |
| `Active` | The rule is enforced. Outbound connections to the destination are allowed. |
| `Failed` | Enforcement didn't succeed. The `enforcementErrorCode` property explains why. |
| `Deleting` | The rule is being removed. It stays in the list until removal completes. |

To check enforcement, call [List Outbound IP Firewall Rules](/rest/api/fabric/core/workspaces/list-outbound-ip-firewall-rules) or
[Get Outbound IP Firewall Rule](/rest/api/fabric/core/workspaces/get-outbound-ip-firewall-rule) with `include=Status`. Before you run
workloads that depend on new or updated rules, confirm that each rule is
`Active`.

## Manage rules when you disable protection or move a workspace

Rules behave differently when you disable outbound access protection or move
your workspace to a capacity in a different region:

- **Disable outbound access protection:** Rules are retained but aren't
  enforced. While protection is disabled, you can't view, create, update, or
  delete rules. If you enable protection again, the retained rules are
  reapplied automatically. Delete any rules you no longer need before you
  disable protection.
- **Move the workspace to a different region:** Rules remain in the original region.
  They're not deleted automatically or moved with the workspace. If you move the
  workspace back to its original region, those rules are restored.

## Limitations

- A workspace can have up to 20 outbound IP firewall rules.
- Each rule specifies a single IPv4 address or a single FQDN. IP address ranges
  (CIDR notation), IPv6 addresses, and wildcard FQDNs (for example,
  `*.contoso.com`) aren't supported.
- Each rule supports up to 20 port entries. A port entry can be a single port,
  a range (for example, `8000-8080`), or `*` for all ports.
- You can't create rules for domains of Azure services that support managed
  private endpoints, or for FQDNs that resolve through Azure Private Link. Use
  [managed private endpoints](security-managed-private-endpoints-overview.md) for those destinations.
- You can't add some reserved and system domains.
- FQDN rules are enforced at the IP level. See
  [FQDN rules are enforced at the IP level](#fqdn-rules-are-enforced-at-the-ip-level).
- Rules apply to supported Spark-based workloads, such as notebooks.

## Troubleshoot

| Symptom | What to do |
|---|---|
| Requests fail with `OutboundAccessProtectionRequired` | Enable outbound access protection on the workspace, then try again. |
| A rule stays `Pending` | Wait a few minutes, then check again with `include=Status`. |
| A rule shows `Failed` | Check `enforcementErrorCode`. Correct the host or ports, or delete and recreate the rule. |
| You can't re-add a host you just deleted | Wait until the deleted rule no longer appears in the list. |
| Connections are blocked even though the rule is `Active` | Confirm that the destination resolves to the expected IP addresses, that the port matches the rule, and that the destination accepts inbound connections from the public internet. |

## Related content

- [List Networking Communication Policies: Outbound IP firewall rule reference](/rest/api/fabric/admin/workspaces/list-networking-communication-policies#outboundipfirewallrule)
- [Workspace outbound access protection overview](workspace-outbound-access-protection-overview.md)
- [Enable workspace outbound access protection](workspace-outbound-access-protection-set-up.md)
- [Managed private endpoints](security-managed-private-endpoints-overview.md)
