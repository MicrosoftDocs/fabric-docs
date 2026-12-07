---
title: "Configure Mirroring for Azure Cosmos DB Accounts With Network Restrictions"
description: Learn how to configure Fabric mirroring for Azure Cosmos DB accounts with network restrictions by using account firewall rules or a virtual network data gateway.
ms.reviewer: jmaldonado, mbrown
ms.date: 11/25/2026
ms.topic: how-to
ai-usage: ai-assisted
zone_pivot_group_filename: mirroring/zone-pivot-groups.json
zone_pivot_groups: mirroring-network-path
---

# Configure mirroring for Azure Cosmos DB accounts with network restrictions

This guide shows you how to mirror an Azure Cosmos DB for NoSQL account into Microsoft Fabric when the account has network restrictions, such as virtual network service endpoints or a private endpoint, while maintaining enhanced network security. Both paths use the **Network ACL** feature to allow Fabric to access your Azure Cosmos DB account as a trusted workspace, authorizing specific Fabric workspace IDs.

Use the selector at the top of this article to choose how Fabric reaches your account:

- **Path 1: Allow Fabric through the account firewall.** No gateway charges, but more manual configuration. You can add IP ranges to the account firewall, or use a network security perimeter with service tags (preview).
- **Path 2: Use a virtual network data gateway.** Your account's public network access stays disabled, but the gateway consumes Fabric capacity while it runs. For more information, see [Billing for the virtual network data gateway](azure-cosmos-db-private-network.md?pivots=gateway-path#billing-for-the-virtual-network-data-gateway).

You perform most steps in the [Azure portal](https://portal.azure.com) and the [Fabric portal](https://app.fabric.microsoft.com). Three Azure Cosmos DB account settings don't have a portal control, so this guide provides Azure CLI and Azure PowerShell commands for them.

> [!VIDEO ba929084-c534-4ed1-a32a-a29e4f1116b0]

## Choose a configuration path

Compare the two paths to decide which one fits your environment.

| | Allow Fabric through the account firewall | Use a virtual network data gateway |
| --- | --- | --- |
| **Cost** | No gateway charges. | The gateway consumes Fabric capacity while it runs. See [Billing](azure-cosmos-db-private-network.md?pivots=gateway-path#billing-for-the-virtual-network-data-gateway). |
| **Public network access on the account** | For private endpoint accounts, temporarily set to **Selected networks** during setup. | For private endpoint accounts, stays disabled throughout setup and mirroring. For virtual network service endpoint accounts, stays on **Selected networks**. |
| **Network configuration** | Add IP ranges for the `DataFactory` and `PowerQueryOnline` service tags to the account firewall, or use a network security perimeter (preview). A PowerShell script can automate this configuration. | Create a delegated subnet, a virtual network data gateway, and a connection. |
| **How you create the mirrored database** | Fabric portal. | Fabric REST API. |
| **Ongoing maintenance** | Allow the IP ranges again before you create a new mirror or change container configuration. | No firewall changes. |

## Prerequisites

- An Azure Cosmos DB for NoSQL account that's configured for Fabric mirroring, including:
  - Continuous backup with 7-day or 30-day retention.
  - Microsoft Entra ID authentication enabled and local authentication (account keys) disabled.
  - Restricted network access by using a private endpoint or virtual network service endpoints.
- A Fabric workspace on a Fabric capacity, in the same Azure region as the write-region for the Azure Cosmos DB account. Use a shared workspace instead of **My workspace**, because workspace IDs are more readily available in shared workspaces. To verify your Fabric workspace region:
  1. Open your Fabric workspace.
  1. Navigate to **Workspace settings** → **Workspace type**.
  1. Note the region of the Fabric capacity.
  1. Ensure this matches your Azure Cosmos DB account region.
- Permissions to complete the configuration:
  - You must be an Azure subscription owner, or have Contributor permissions on the Azure Cosmos DB account, to configure RBAC, the network ACL bypass capability, and the trusted Fabric workspace. To learn how to assign this role to a user, see [Assign a user as an administrator of an Azure subscription with conditions](/azure/role-based-access-control/role-assignments-portal-subscription-admin).
  - You must be an Admin in the target Fabric workspace.

::: zone pivot="gateway-path"

- A Fabric capacity that supports virtual network data gateways: a P SKU, an F SKU, or an A4 or higher SKU. For F SKUs, use F8 or higher when possible.
- The `Microsoft.PowerPlatform` resource provider registered on your subscription. See [Register the Microsoft.PowerPlatform resource provider](#register-the-microsoftpowerplatform-resource-provider).

::: zone-end

> [!TIP]
> Get your Fabric workspace ID before you start. Open the workspace in the [Fabric portal](https://app.fabric.microsoft.com), and copy the GUID from the URL segment `/groups/{workspace-id}/`. You enter it in [Step 1](#step-1-sign-in-and-define-your-variables).

> [!NOTE]
> [Step 1](#step-1-sign-in-and-define-your-variables) defines shell variables, such as `RESOURCE_GROUP`, `COSMOS_ACCOUNT`, and `FABRIC_WORKSPACE_ID`, that the later steps reuse. Run the whole walkthrough in the same terminal session. If you close the session, rerun Step 1 to redefine the variables.

::: zone pivot="firewall-path"

## Quick start: Automated configuration with PowerShell

> [!IMPORTANT]
> This PowerShell script requires you to be an Admin in the target Fabric Workspace.

For a streamlined setup experience, use the provided PowerShell script that automates all configuration steps. The script performs the following actions:

1. **Configures RBAC permissions** - Creates a custom role with the read permissions that Fabric mirroring needs and assigns it to you. Also assigns the built-in Data Contributor role to you if you don't already have it.
1. **Sets up IP firewall rules** - Enables **Selected networks** and adds IP firewall rules for the DataFactory, PowerBI, and PowerPlatformInfra service tags in your region and the PowerQueryOnline service tag in all regions, to allow these services to initialize mirroring.
1. **Enables Network ACL capability** - Activates the `EnableFabricNetworkAclBypass` feature on your Cosmos DB account to allow a Fabric workspace to authenticate as a trusted resource.
1. **Configures trusted workspace** - Authorizes your Fabric workspace ID.
1. **Restores network settings** - Disables public network access again if the account started with it disabled, or restores your original IP rules if it started with public access enabled.

### Run the automated script

1. Download the PowerShell script [ps-account-setup-cosmos-pe-mirroring.ps1](https://github.com/Azure-Samples/azure-docs-powershell-samples/blob/main/azure-cosmosdb/common/ps-account-setup-cosmos-pe-mirroring.ps1).

1. Open PowerShell as Administrator and run the following commands to authenticate and set your subscription context:

    ```powershell
    # Connect to Azure
    Connect-AzAccount
    
    # Set your subscription context
    Set-AzContext -Subscription "<subscriptionId>"
    ```

1. Run the private network configuration script to set up mirroring

    ```powershell
    .\ps-account-setup-cosmos-pe-mirroring.ps1
    ```

1. Provide the following information when prompted:
    - Azure Subscription ID
    - Resource Group name
    - Cosmos DB account name
    - Fabric Workspace name
    - Azure region for service tag filtering (for example, `westus3`)

1. The script guides you through each step with confirmation prompts. Review and confirm each action.

1. When prompted, create your mirrored database in Fabric while the account is temporarily accessible. See [Create the mirrored database](#create-the-mirrored-database).

1. After mirroring is created, return to the script and press `Y` to have it restore your original network access setting. The script doesn't remove the RBAC assignments, network ACL capability, or trusted workspace configuration. If it added IP firewall rules to an account with public network access disabled, the rules stay but have no effect, and mirroring continues to work through the network ACL bypass.

If you prefer manual configuration or need to understand the detailed steps, follow the configuration steps below.

::: zone-end

::: zone pivot="gateway-path"

## How the virtual network data gateway path works

> [!IMPORTANT]
> The mirroring interface can't use a virtual network data gateway connection. The **mirrored Azure Cosmos DB** experience only offers cloud connections, so the gateway connection that you create in [Create the Azure Cosmos DB v2 connection](#create-the-azure-cosmos-db-v2-connection) isn't selectable there. As a result, you must create the mirrored database by using the Fabric REST API, as described in [Create the mirrored database with the Fabric REST API](#create-the-mirrored-database-with-the-fabric-rest-api). This behavior is a current product gap in Fabric mirroring, not a configuration error.

The virtual network data gateway-based connection and trusted-workspace network ACL bypass work together to enable access to your Azure Cosmos DB account when public network access is disabled.

Use the gateway for connection creation and connection testing, and configure the trusted-workspace network ACL bypass to authorize your Fabric workspace to access the account.

The Azure Cosmos DB connector runs in the Fabric Replicator service, not on the virtual network data gateway. Ongoing mirroring data travels over an internal Microsoft network and doesn't traverse the public internet. This traffic doesn't traverse your virtual network data gateway or your private endpoint.

This configuration supports mirroring from an account with a private endpoint. It doesn't provide ongoing mirroring through that private endpoint.

The gateway subnet reaches your account according to its network configuration:

| Azure Cosmos DB network configuration | Public network access | How the gateway subnet is permitted |
| --- | --- | --- |
| **Private endpoint** (validated in this guide) | Disabled | The gateway subnet resolves the account to its private endpoint through private DNS. |
| **Virtual network service endpoints** | Enabled with **Selected networks** | Enable the `Microsoft.AzureCosmosDB` service endpoint on the gateway's delegated subnet, and then add that subnet as a virtual network rule on the account. |

This path is written and validated for the private endpoint configuration with public network access disabled. The virtual network service endpoint variant uses the same mechanism.

## Register the Microsoft.PowerPlatform resource provider

When you register this provider, the virtual network data gateway can create its link into your virtual network.

To register the provider in the Azure portal:

1. Open your subscription, and then select **Settings** > **Resource providers**.
1. Search for `Microsoft.PowerPlatform`, select it, and then select **Register**. Skip this step if the provider already shows **Registered**.

:::image type="content" source="./media/azure-cosmos-db-private-network/register-power-platform-resource-provider.png" alt-text="Screenshot of the subscription Resource providers page with the Microsoft.PowerPlatform provider registered." lightbox="./media/azure-cosmos-db-private-network/register-power-platform-resource-provider.png":::

Alternatively, register the provider by using the Azure CLI or Azure PowerShell.

### [Azure CLI](#tab/azure-cli)

```azurecli
az account set --subscription "<subscriptionId>"
az provider register --namespace Microsoft.PowerPlatform

# Verify. Repeat until the command returns "Registered", because registration is asynchronous.
az provider show --namespace Microsoft.PowerPlatform --query registrationState -o tsv
```

### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
Set-AzContext -Subscription "<subscriptionId>"
Register-AzResourceProvider -ProviderNamespace Microsoft.PowerPlatform

# Verify. Repeat until the command returns "Registered", because registration is asynchronous.
(Get-AzResourceProvider -ProviderNamespace Microsoft.PowerPlatform).RegistrationState
```

---

::: zone-end

## Prepare the Azure Cosmos DB account

Complete the following steps to sign in, define your variables, and configure the Azure Cosmos DB account for trusted access. These steps are common to both paths.

::: zone pivot="firewall-path"

> [!NOTE]
> If you use the automated PowerShell script in [Quick start: Automated configuration with PowerShell](#quick-start-automated-configuration-with-powershell), the script performs the equivalent of these steps, [Configure network access](#configure-network-access), and [Restore original network settings](#restore-original-network-settings-optional-for-private-endpoints). When the script prompts you, skip to [Create the mirrored database](#create-the-mirrored-database).

::: zone-end

### Step 1: Sign in and define your variables

Sign in to Azure and define the values that the commands in this article reuse. Run these commands once in the terminal that you keep open for the whole walkthrough. The later steps reference these variables, so you don't reenter the values. The commands capture your principal ID and tenant ID for you.

#### [Azure CLI](#tab/azure-cli)

```azurecli
# Sign in and set your subscription context.
az login
az account set --subscription "<subscriptionId>"

# Values you provide.
RESOURCE_GROUP="<resource-group-name>"        # Resource group of the Azure Cosmos DB account
COSMOS_ACCOUNT="<account-name>"               # Azure Cosmos DB account name
COSMOS_DATABASE="<cosmos-mirror-database>"    # Database to mirror
FABRIC_WORKSPACE_ID="<fabric-workspace-id>"   # GUID from the Fabric workspace URL
MIRROR_NAME="<env>-mirror"                    # Name for the mirrored database

# Values derived and captured for you.
COSMOS_ENDPOINT="${COSMOS_ACCOUNT}.documents.azure.com"
PRINCIPAL_ID=$(az ad signed-in-user show --query id -o tsv)
TENANT_ID=$(az account show --query tenantId -o tsv)
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
# Sign in and set your subscription context.
Connect-AzAccount
Set-AzContext -Subscription "<subscriptionId>"

# Values you provide.
$RESOURCE_GROUP      = "<resource-group-name>"     # Resource group of the Azure Cosmos DB account
$COSMOS_ACCOUNT      = "<account-name>"            # Azure Cosmos DB account name
$COSMOS_DATABASE     = "<cosmos-mirror-database>"  # Database to mirror
$FABRIC_WORKSPACE_ID = "<fabric-workspace-id>"     # GUID from the Fabric workspace URL
$MIRROR_NAME         = "<env>-mirror"              # Name for the mirrored database

# Values derived and captured for you.
$COSMOS_ENDPOINT = "$COSMOS_ACCOUNT.documents.azure.com"
$PRINCIPAL_ID    = (Get-AzADUser -SignedIn).Id
$TENANT_ID       = (Get-AzContext).Tenant.Id
```

---

### Step 2: Grant Azure Cosmos DB data-plane permissions

Grant the identity that creates the Fabric connection, which is typically you, the metadata and analytics read actions that Fabric mirroring needs, plus the built-in Data Contributor role. Azure Cosmos DB data-plane role-based access control (RBAC) doesn't have a portal control, so use the Azure CLI or Azure PowerShell.

> [!IMPORTANT]
> The user must have Cosmos DB Data Contributor or higher permissions to configure mirroring. Without this role, the mirroring configuration fails. To learn more, see [Cosmos DB Built-in Data Contributor](/azure/cosmos-db/nosql/reference-data-plane-security#cosmos-db-built-in-data-contributor).

#### [Azure CLI](#tab/azure-cli)

```azurecli
az cosmosdb sql role definition create -a "$COSMOS_ACCOUNT" -g "$RESOURCE_GROUP" --body '{
  "RoleName": "Fabric Mirroring Metadata Reader",
  "Type": "CustomRole",
  "AssignableScopes": ["/"],
  "Permissions": [{ "DataActions": [
    "Microsoft.DocumentDB/databaseAccounts/readMetadata",
    "Microsoft.DocumentDB/databaseAccounts/readAnalytics"
  ]}]
}'
ROLE_ID=$(az cosmosdb sql role definition list -a "$COSMOS_ACCOUNT" -g "$RESOURCE_GROUP" \
  --query "[?roleName=='Fabric Mirroring Metadata Reader'].id | [0]" -o tsv)
az cosmosdb sql role assignment create -a "$COSMOS_ACCOUNT" -g "$RESOURCE_GROUP" --scope "/" \
  --principal-id "$PRINCIPAL_ID" --role-definition-id "$ROLE_ID"
az cosmosdb sql role assignment create -a "$COSMOS_ACCOUNT" -g "$RESOURCE_GROUP" --scope "/" \
  --principal-id "$PRINCIPAL_ID" --role-definition-id 00000000-0000-0000-0000-000000000002
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
New-AzCosmosDBSqlRoleDefinition -AccountName $COSMOS_ACCOUNT -ResourceGroupName $RESOURCE_GROUP `
  -Type CustomRole -RoleName "Fabric Mirroring Metadata Reader" -AssignableScope "/" `
  -DataAction @(
    'Microsoft.DocumentDB/databaseAccounts/readMetadata',
    'Microsoft.DocumentDB/databaseAccounts/readAnalytics')
$roleId = (Get-AzCosmosDBSqlRoleDefinition -AccountName $COSMOS_ACCOUNT -ResourceGroupName $RESOURCE_GROUP |
  Where-Object RoleName -eq "Fabric Mirroring Metadata Reader").Id
New-AzCosmosDBSqlRoleAssignment -AccountName $COSMOS_ACCOUNT -ResourceGroupName $RESOURCE_GROUP -Scope "/" `
  -PrincipalId $PRINCIPAL_ID -RoleDefinitionId $roleId
New-AzCosmosDBSqlRoleAssignment -AccountName $COSMOS_ACCOUNT -ResourceGroupName $RESOURCE_GROUP -Scope "/" `
  -PrincipalId $PRINCIPAL_ID -RoleDefinitionName "Cosmos DB Built-in Data Contributor"
```

---

To learn more about applying custom RBAC policies, see [Grant data plane role-based access](/azure/cosmos-db/nosql/how-to-connect-role-based-access-control?pivots=azure-cli#grant-data-plane-role-based-access).

### Step 3: Add the Fabric network ACL bypass capability

The `EnableFabricNetworkAclBypass` capability lets an authorized Fabric workspace bypass the account's network ACLs. This capability doesn't have a portal control, so add it by using the Azure CLI or Azure PowerShell.

#### [Azure CLI](#tab/azure-cli)

Run these commands in Bash. The `--capabilities` flag replaces the entire capability list. The query retrieves existing capabilities other than `EnableFabricNetworkAclBypass`, which the update includes once. The `&&` operators prevent later commands from running if an earlier command fails.

```bash
CURRENT_CAPABILITIES=$(az cosmosdb show -g "$RESOURCE_GROUP" -n "$COSMOS_ACCOUNT" \
  --query "capabilities[?name!='EnableFabricNetworkAclBypass'].name" -o tsv) &&
az cosmosdb update -g "$RESOURCE_GROUP" -n "$COSMOS_ACCOUNT" \
  --capabilities $CURRENT_CAPABILITIES EnableFabricNetworkAclBypass &&
az cosmosdb show -g "$RESOURCE_GROUP" -n "$COSMOS_ACCOUNT" \
  --query "capabilities[].name" -o tsv
```

Leave `$CURRENT_CAPABILITIES` unquoted in the update command so Bash passes each capability name as a separate argument.

#### [Azure PowerShell](#tab/azure-powershell)

The following commands preserve existing capabilities:

```azurepowershell
$cosmosAccountResource = Get-AzResource -ResourceGroupName $RESOURCE_GROUP -Name $COSMOS_ACCOUNT -ResourceType "Microsoft.DocumentDB/databaseAccounts"
if ($cosmosAccountResource.Properties.capabilities.name -notcontains "EnableFabricNetworkAclBypass") {
    $cosmosAccountResource.Properties.capabilities += @{ name = "EnableFabricNetworkAclBypass" }
    $cosmosAccountResource | Set-AzResource -UsePatchSemantics -Force
}

# Verify.
(Get-AzResource -ResourceGroupName $RESOURCE_GROUP -Name $COSMOS_ACCOUNT `
  -ResourceType "Microsoft.DocumentDB/databaseAccounts").Properties.capabilities.name
```

---

### Step 4: Authorize the trusted Fabric workspace

Authorize your Fabric workspace ID as a trusted resource so that it can reach the account through the network ACL bypass. This setting doesn't have a portal control, so use the Azure CLI or Azure PowerShell.

#### [Azure CLI](#tab/azure-cli)

```azurecli
az cosmosdb update -g "$RESOURCE_GROUP" -n "$COSMOS_ACCOUNT" --network-acl-bypass AzureServices \
  --network-acl-bypass-resource-ids \
  "/tenants/$TENANT_ID/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/Fabric/providers/Microsoft.Fabric/workspaces/$FABRIC_WORKSPACE_ID"
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
Update-AzCosmosDBAccount -ResourceGroupName $RESOURCE_GROUP -Name $COSMOS_ACCOUNT -NetworkAclBypass AzureServices `
  -NetworkAclBypassResourceId "/tenants/$TENANT_ID/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/Fabric/providers/Microsoft.Fabric/workspaces/$FABRIC_WORKSPACE_ID"
```

---

Azure also surfaces steps 2 through 4 in the account's **Mirroring in Fabric** page, under **Apply RBAC policies** and **Configure private networks**, as the same commands.

::: zone pivot="firewall-path"

## Configure network access

Configure your Azure Cosmos DB account's firewall so that Fabric services can reach it as a trusted workspace. You don't need a virtual network data gateway, so there are no gateway charges. This path supports two network security configurations:

- **Virtual network**: Restrict access to your Azure Cosmos DB account to specific virtual network subnets. With this configuration, you maintain **Selected networks** access and add the necessary Azure service IP addresses.
- **Private endpoint**: Provide a private IP address from your virtual network to your Azure Cosmos DB account, keeping all traffic on the Microsoft backbone network. This configuration requires temporarily enabling **Selected networks** to add Fabric service IPs during mirroring setup.

> [!IMPORTANT]
> Manual configuration using Azure service IP ranges requires downloading and applying more than 800 IPv4 address ranges for PowerQueryOnline from the [Azure IP Ranges and Service Tags](https://www.microsoft.com/download/details.aspx?id=56519) file. We recommend using the [PowerShell script](#quick-start-automated-configuration-with-powershell) to handle the Azure Cosmos DB network configuration, or use a network security perimeter with service tags (see Method B).

> [!IMPORTANT]
> **For private endpoint users only:** Before adding IP addresses, you must temporarily enable **Selected networks** under Public network access to allow Fabric service IPs:
>
> :::image type="content" source="./media/azure-cosmos-db-private-network/public-access-disabled.png" alt-text="Screenshot showing disabled public network access for private endpoints." lightbox="./media/azure-cosmos-db-private-network/public-access-disabled-full.png":::
>
> 1. Navigate to your Azure Cosmos DB account in the [Azure portal](https://portal.azure.com).
> 1. In the resource menu, select **Networking** under **Settings**.
> 1. Under **Public network access**, select **Selected networks**.
>
> :::image type="content" source="./media/azure-cosmos-db-private-network/public-access-enabled-without-internet-protocols.png" alt-text="Screenshot showing enabled public network access set to selected networks." lightbox="./media/azure-cosmos-db-private-network/public-access-enabled-without-internet-protocols-full.png":::
>
> After mirroring is configured, you can restore your original network settings. See [Restore original network settings](#restore-original-network-settings-optional-for-private-endpoints).
> This **does not** enable access from all networks. For private endpoint-enabled accounts, the **All networks** option is blocked and can't be selected.

### Add Azure service IP addresses

> [!NOTE]
> Both the DataFactory and PowerQueryOnline service tags are required. Without PowerQueryOnline, Fabric can't test the connection to your account. Without DataFactory, Fabric can't list your databases. The manual steps in this guide use only these two service tags. The PowerShell script also adds the PowerBI and PowerPlatformInfra service tags for your region. If the IP address in a blocked-request error belongs to one of those tags, add that tag's IP ranges for your region. A network security perimeter (Method B) also requires the PowerBI service tag.

Choose one of the following methods to allow Fabric service access:

**Method A: Manual IP address configuration**

:::image type="content" source="./media/azure-cosmos-db-private-network/public-access-enabled-with-internet-protocols.png" alt-text="Screenshot showing public network access with IP addresses added to firewall." lightbox="./media/azure-cosmos-db-private-network/public-access-enabled-with-internet-protocols-full.png":::

Azure firewall does not currently support IPv6. If you add an IPv6 address to a rule, the update fails. To learn more, visit [Azure Firewall known issues and limitations](/azure/firewall/firewall-known-issues#azure-firewall-premium-known-issues).

1. Download the latest Azure Service Tags JSON file from [Azure IP Ranges and Service Tags](https://www.microsoft.com/download/details.aspx?id=56519).

1. Extract IPv4 address ranges for DataFactory for your Fabric capacity region:
    - `DataFactory.<region>` - For example, `DataFactory.WestUS3`

1. Extract **ALL** IPv4 address ranges for PowerQueryOnline:
    - `PowerQueryOnline.<region>` - For example, `PowerQueryOnline.WestUS3` and `PowerQueryOnline.EastUS`.
    - Also include `PowerQueryOnline` with no region appended in the name.

    You can remove duplicates, which results in approximately 400+ IPv4 addresses that you must add manually to the Azure Cosmos DB IP firewall rules.

1. In the Azure portal, navigate to your Azure Cosmos DB account.

1. In the resource menu, select **Networking** under **Settings**.

1. Under **Firewall**, add the IP address ranges you extracted.

    You must add all IPv4 address ranges for the DataFactory and PowerQueryOnline services. Adding only a subset of addresses might cause connectivity issues. The provided PowerShell script automates this process.

1. Ensure your existing network rules (virtual network rules or private endpoint connections) remain in place.

1. Select **Save** to apply your changes.

**Method B: Network Security Perimeter with service tags (preview)**

Use Network Security Perimeter (NSP) to allow access by using service tags. A service tag includes the IP addresses for a service, so you don't download or enter IP ranges manually.

:::image type="content" source="./media/azure-cosmos-db-private-network/network-security-perimeter-inbound-access-rule.png" alt-text="Screenshot showing Network Security Perimeter configured with service tags." lightbox="./media/azure-cosmos-db-private-network/network-security-perimeter-inbound-access-rule-full.png":::

> [!NOTE]
> Network Security Perimeter support for Azure Cosmos DB is currently in preview. For more information, see [Network Security Perimeter concepts](/azure/private-link/network-security-perimeter-concepts#onboarded-private-link-resources).

1. In the Azure portal, navigate to your Azure Cosmos DB account.

1. In the resource menu, select **Networking** under **Settings**.

1. Select **Network Security Perimeter** at the top of the page.

1. Create or select an existing Network Security Perimeter, and associate your account with its profile in **Enforced** mode.

1. Add the following service tags to your inbound access rules:
    - `DataFactory.<region>` for your Fabric capacity region. For example, `DataFactory.WestUS3`.
    - `PowerQueryOnline` with no region appended. This single tag covers the IP addresses for every region.
    - `PowerBI.<region>` for your Fabric capacity region. For example, `PowerBI.WestUS3`. Fabric uses these addresses to replicate your data after you create the mirrored database.

1. Ensure your existing network rules (virtual network rules or private endpoint connections) remain in place.

1. Select **Save** to apply your changes.

This save operation can take 5-15 minutes to complete. Later rule changes can take several minutes to take effect.

## Create the mirrored database

Create your mirrored database in the Fabric portal:

1. Navigate to the [Fabric portal](https://app.fabric.microsoft.com/).

1. Open the workspace you configured for trusted access.

1. In the navigation menu, select **Create**.

1. Locate the **Mirror data** section, and then select **Mirrored Azure Cosmos DB**.

1. Provide a name for the mirrored database and then select **Create**.

1. In the **New connection** section, select **Azure Cosmos DB v2**.

    :::image type="content" source="./media/azure-cosmos-db-private-network/mirror-artifact-connection-sign-in.png" alt-text="Screenshot showing an Azure Cosmos DB mirroring configuration setup screen before OAuth authentication." lightbox="./media/azure-cosmos-db-private-network/mirror-artifact-connection-sign-in-full.png":::

1. Provide credentials for the Azure Cosmos DB for NoSQL account:

    | Account credentials | Value |
    | --- | --- |
    | **Azure Cosmos DB endpoint** | URL endpoint for the source account. |
    | **Connection name** | Unique name for the connection. |
    | **Authentication kind** | Select *Organizational account*. |
    | **Organizational account** | Access token from Microsoft Entra ID. |

    Private network support for Azure Cosmos DB mirroring is only available for OAuth-based authentication.

    :::image type="content" source="./media/azure-cosmos-db-private-network/mirror-artifact-connection-connect.png" alt-text="Screenshot showing an Azure Cosmos DB mirroring configuration setup screen after OAuth authentication." lightbox="./media/azure-cosmos-db-private-network/mirror-artifact-connection-connect-full.png":::

1. Select **Connect**.

1. Select a database to mirror. Optionally, select specific containers to mirror.

1. Select **Connect** to start the mirroring process.

    :::image type="content" source="./media/azure-cosmos-db-private-network/mirror-artifact-running.png" alt-text="Screenshot showing a successfully running mirroring artifact with private endpoints enabled." lightbox="./media/azure-cosmos-db-private-network/mirror-artifact-running-full.png":::

1. Monitor replication to verify the connection is working properly. See [Verify replication](#verify-replication).

### Restore original network settings (optional for private endpoints)

After successfully creating the mirror and verifying replication, disable Public network access to restore your private endpoint-only configuration. You can do this using the Azure portal, the Azure CLI, or Azure PowerShell.

To use the Azure portal:

1. Navigate to your Azure Cosmos DB account in the [Azure portal](https://portal.azure.com).

1. In the resource menu, select **Networking** under **Settings**.

1. Under **Public network access**, select **Disabled**.

1. Select **Save** to apply your changes.

Alternatively, use the Azure CLI or Azure PowerShell.

#### [Azure CLI](#tab/azure-cli)

```azurecli
az cosmosdb update -g "$RESOURCE_GROUP" -n "$COSMOS_ACCOUNT" --public-network-access DISABLED
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
Update-AzCosmosDBAccount -ResourceGroupName $RESOURCE_GROUP -Name $COSMOS_ACCOUNT -PublicNetworkAccess "Disabled"
```

---

This operation can take 5-15 minutes to complete.

After disabling public access, verify that mirroring continues to work. The Network ACL allows your Fabric workspace to access your account through the authorized workspace even with public access disabled.

::: zone-end

::: zone pivot="gateway-path"

## Create the delegated gateway subnet

A standard private-link Azure Cosmos DB deployment includes only your web app and private endpoint subnets. It doesn't include a gateway subnet. The virtual network data gateway needs its own dedicated, delegated subnet.

Your account is reachable through an approved private endpoint, with public network access disabled. This configuration is the starting point.

:::image type="content" source="./media/azure-cosmos-db-private-network/cosmos-networking-public-access-disabled.png" alt-text="Screenshot of the Azure Cosmos DB Networking page with public network access set to Disabled." lightbox="./media/azure-cosmos-db-private-network/cosmos-networking-public-access-disabled.png":::

:::image type="content" source="./media/azure-cosmos-db-private-network/cosmos-networking-private-endpoint.png" alt-text="Screenshot of the Azure Cosmos DB Networking page showing the approved private endpoint under Private access." lightbox="./media/azure-cosmos-db-private-network/cosmos-networking-private-endpoint.png":::

1. From the Azure Cosmos DB account, select **Networking** > **Private access**, open the private endpoint, and then open its virtual network. You can also go directly to the virtual network.

1. Select **Subnets** > **+ Subnet**.

    :::image type="content" source="./media/azure-cosmos-db-private-network/virtual-network-add-subnet.png" alt-text="Screenshot of the virtual network Subnets page with the Add subnet button highlighted." lightbox="./media/azure-cosmos-db-private-network/virtual-network-add-subnet.png":::

1. Configure the subnet with the following settings:

    | Setting | Value | Notes |
    | --- | --- | --- |
    | **Name** | `snet-fabric` | Use any name that's dedicated to the gateway. |
    | **Size or address range** | `/27` (32 addresses) | The minimum size is `/27`. A smaller range is rejected. The range must not overlap other subnets. |
    | **Enable private subnet (no default outbound access)** | Cleared | Leave this option cleared so the subnet keeps default outbound access to Microsoft Entra ID, which the OAuth sign-in in [Create the Azure Cosmos DB v2 connection](#create-the-azure-cosmos-db-v2-connection) requires. |
    | **Subnet delegation** | `Microsoft.PowerPlatform/vnetaccesslinks` | Required. This delegation makes the subnet a gateway subnet. |
    | **Private endpoint network policies** | Disabled | Recommended. |

    :::image type="content" source="./media/azure-cosmos-db-private-network/add-subnet-address-range.png" alt-text="Screenshot of the Add subnet pane showing a slash 27 address range with the private subnet option cleared." lightbox="./media/azure-cosmos-db-private-network/add-subnet-address-range.png":::

    Under **Subnet delegation**, select `Microsoft.PowerPlatform/vnetaccesslinks`.

    :::image type="content" source="./media/azure-cosmos-db-private-network/add-subnet-delegation-power-platform.png" alt-text="Screenshot of the Add subnet pane with subnet delegation set to Microsoft.PowerPlatform/vnetaccesslinks." lightbox="./media/azure-cosmos-db-private-network/add-subnet-delegation-power-platform.png":::

1. Select **Add**.

The subnet must be dedicated, with no other resources. It must have line of sight to Azure Cosmos DB, either in the same virtual network as the private endpoint or in a peered virtual network with routing, and it must resolve the account's private DNS zone, `privatelink.documents.azure.com`.

The virtual network data gateway must reach Microsoft Entra ID (`login.microsoftonline.com`) to complete the OAuth sign-in in [Create the Azure Cosmos DB v2 connection](#create-the-azure-cosmos-db-v2-connection). Leaving **Enable private subnet (no default outbound access)** cleared keeps the default outbound access that the gateway needs. After March 31, 2026, default outbound access is retired, so attach a NAT gateway to the subnet. For more information, see [Gateway OAuth invalid token error](#gateway-oauth-invalid-token-error).

## Configure the gateway, connection, and mirror

Create the virtual network data gateway, create a connection that uses it, and then create the mirrored database.

### Create the virtual network data gateway

1. In the [Fabric portal](https://app.fabric.microsoft.com), select the **Settings** gear, and then select **Manage connections and gateways**.

1. Select the **Virtual network data gateways** tab, and then select **+ New**.

1. Select the following information:
    - **License capacity**: your active Fabric capacity.
    - **Azure subscription**: your subscription.
    - **Resource group**: your resource group.
    - **Virtual network**: your virtual network.
    - **Subnet**: `snet-fabric` from [Create the delegated gateway subnet](#create-the-delegated-gateway-subnet).
    - **Name**: a name for the gateway.
    - **Inactivity time before hibernation**: an inactivity timeout, under **Advanced options**. A shorter timeout reduces charges. See [Billing for the virtual network data gateway](#billing-for-the-virtual-network-data-gateway).

    :::image type="content" source="./media/azure-cosmos-db-private-network/fabric-new-virtual-network-data-gateway.png" alt-text="Screenshot of the Fabric New virtual network data gateway dialog box." lightbox="./media/azure-cosmos-db-private-network/fabric-new-virtual-network-data-gateway.png":::

1. Select **Save**. Fabric provisions the gateway inside your virtual network, in the same region.

### Create the Azure Cosmos DB v2 connection

1. In **Manage connections and gateways**, select **Connections** > **+ New**.

1. For the connectivity type, select **Virtual network**.

1. For **Gateway cluster name**, select the virtual network data gateway that you created in [Create the virtual network data gateway](#create-the-virtual-network-data-gateway).

1. For **Connection name**, enter a name.

1. For **Connection type**, select **Azure Cosmos DB v2**.

1. For **Cosmos DB Endpoint**, enter `https://<account-name>.documents.azure.com:443/`.

1. For **Authentication method**, select **OAuth 2.0**, select **Edit credentials**, and then sign in. Leave **Skip test connection** cleared so that Fabric validates the connection.

1. For **Privacy level**, select **Organizational**.

1. Select **Create**.

    :::image type="content" source="./media/azure-cosmos-db-private-network/fabric-new-connection-cosmos-db.png" alt-text="Screenshot of the Fabric New connection dialog box configured for a virtual network connection to Azure Cosmos DB v2 with OAuth 2.0." lightbox="./media/azure-cosmos-db-private-network/fabric-new-connection-cosmos-db.png":::

This configuration supports OAuth-based authentication only. When you select **Virtual network** connectivity and a **Gateway cluster name**, you use the gateway for connection creation and connection testing. This selection doesn't move the Azure Cosmos DB connector or ongoing mirroring traffic to the gateway.

> [!WARNING]
> If you get the error *OAuth login through the data gateway was unsuccessful. The service returned an invalid token.*, the gateway subnet is missing outbound access to Microsoft Entra ID. For the fix, see [Gateway OAuth invalid token error](#gateway-oauth-invalid-token-error).

### Create the mirrored database with the Fabric REST API

Because the mirroring interface can't use a virtual network data gateway connection, create the mirrored database with the Fabric REST API and reference the connection from [Create the Azure Cosmos DB v2 connection](#create-the-azure-cosmos-db-v2-connection). Creating the mirrored database is a three-part sequence:

1. **Resolve the connection ID.** The API rejects the display name, and the Fabric portal doesn't surface the connection GUID, so the script resolves it from the `COSMOS_ENDPOINT` value that [Step 1](#step-1-sign-in-and-define-your-variables) builds from your account name.
1. **Create the item with a definition.** The mirrored database must be created with a `definition` that contains two Base64-encoded parts: `mirroring.json`, which holds the source and target properties, and `.platform`, which holds the item metadata. Posting top-level `properties` instead creates an empty shell whose source and source connection are blank in Fabric and that never starts.
1. **Start mirroring.** Call `startMirroring` on the new item to begin replication.

Run the whole block in the terminal that you kept open, which already has the variables from [Step 1](#step-1-sign-in-and-define-your-variables).

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
$fabricToken     = Get-AzAccessToken -ResourceUrl 'https://api.fabric.microsoft.com'
$fabricTokenText = if ($fabricToken.Token -is [securestring]) { [Net.NetworkCredential]::new('', $fabricToken.Token).Password } else { $fabricToken.Token }
$fabricHeaders   = @{ Authorization = "Bearer $fabricTokenText"; 'Content-Type' = 'application/json' }

# 1. Resolve the connection ID (GUID) by the Azure Cosmos DB host (the virtual network gateway connection).
$CONNECTION_ID = ((Invoke-RestMethod -Uri 'https://api.fabric.microsoft.com/v1/connections' -Headers $fabricHeaders).value |
                  Where-Object { $_.connectionDetails.type -eq 'CosmosDB' -and $_.connectivityType -eq 'VirtualNetworkGateway' -and $_.connectionDetails.path -like "*$COSMOS_ENDPOINT*" } |
                  Select-Object -First 1).id

# 2. Build the definition: mirroring.json (source and target) plus .platform (item metadata).
$mirroringJson = @{
  properties = @{
    source = @{ type = 'CosmosDb'; typeProperties = @{ connection = $CONNECTION_ID; database = $COSMOS_DATABASE } }
    target = @{ type = 'MountedRelationalDatabase'; typeProperties = @{ defaultSchema = 'dbo'; format = 'Delta' } }
  }
} | ConvertTo-Json -Depth 20
$platformJson = @{
  '$schema' = 'https://developer.microsoft.com/json-schemas/fabric/gitIntegration/platformProperties/2.0.0/schema.json'
  metadata  = @{ type = 'MirroredDatabase'; displayName = $MIRROR_NAME }
  config    = @{ version = '2.0'; logicalId = '00000000-0000-0000-0000-000000000000' }
} | ConvertTo-Json -Depth 20
$toBase64 = { param($text) [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($text)) }

$requestBody = @{
  displayName = $MIRROR_NAME
  definition  = @{
    parts = @(
      @{ path = 'mirroring.json'; payload = (& $toBase64 $mirroringJson); payloadType = 'InlineBase64' },
      @{ path = '.platform';      payload = (& $toBase64 $platformJson);  payloadType = 'InlineBase64' }
    )
  }
} | ConvertTo-Json -Depth 20

# 3. Create the mirrored database, and then start replication.
Invoke-RestMethod -Method Post -Uri "https://api.fabric.microsoft.com/v1/workspaces/$FABRIC_WORKSPACE_ID/mirroredDatabases" -Headers $fabricHeaders -Body $requestBody | Out-Null
Start-Sleep -Seconds 5
$MIRROR_ID = ((Invoke-RestMethod -Uri "https://api.fabric.microsoft.com/v1/workspaces/$FABRIC_WORKSPACE_ID/mirroredDatabases" -Headers $fabricHeaders).value |
              Where-Object displayName -eq $MIRROR_NAME | Select-Object -First 1).id
Invoke-RestMethod -Method Post -Uri "https://api.fabric.microsoft.com/v1/workspaces/$FABRIC_WORKSPACE_ID/mirroredDatabases/$MIRROR_ID/startMirroring" -Headers $fabricHeaders
```

#### [Azure CLI](#tab/azure-cli)

```azurecli
FABRIC_TOKEN=$(az account get-access-token --resource https://api.fabric.microsoft.com --query accessToken -o tsv)

# 1. Resolve the connection ID (GUID) by the Azure Cosmos DB host (the virtual network gateway connection).
CONNECTION_ID=$(curl -sS "https://api.fabric.microsoft.com/v1/connections" -H "Authorization: Bearer $FABRIC_TOKEN" | jq -r --arg e "$COSMOS_ENDPOINT" 'first(.value[] | select(.connectionDetails.type=="CosmosDB" and .connectivityType=="VirtualNetworkGateway" and (.connectionDetails.path|contains($e))) | .id)')

# 2. Build the definition parts (Base64): mirroring.json (source and target) plus .platform (metadata).
MIRRORING_B64=$(jq -cn --arg c "$CONNECTION_ID" --arg d "$COSMOS_DATABASE" '{properties:{source:{type:"CosmosDb",typeProperties:{connection:$c,database:$d}},target:{type:"MountedRelationalDatabase",typeProperties:{defaultSchema:"dbo",format:"Delta"}}}}' | base64 -w0)
PLATFORM_B64=$(jq -cn --arg n "$MIRROR_NAME" '{"$schema":"https://developer.microsoft.com/json-schemas/fabric/gitIntegration/platformProperties/2.0.0/schema.json",metadata:{type:"MirroredDatabase",displayName:$n},config:{version:"2.0",logicalId:"00000000-0000-0000-0000-000000000000"}}' | base64 -w0)
REQUEST_BODY=$(jq -cn --arg n "$MIRROR_NAME" --arg m "$MIRRORING_B64" --arg p "$PLATFORM_B64" '{displayName:$n,definition:{parts:[{path:"mirroring.json",payload:$m,payloadType:"InlineBase64"},{path:".platform",payload:$p,payloadType:"InlineBase64"}]}}')

# 3. Create the mirrored database, and then start replication.
curl -sS -X POST "https://api.fabric.microsoft.com/v1/workspaces/$FABRIC_WORKSPACE_ID/mirroredDatabases" -H "Authorization: Bearer $FABRIC_TOKEN" -H "Content-Type: application/json" -d "$REQUEST_BODY"
sleep 5
MIRROR_ID=$(curl -sS "https://api.fabric.microsoft.com/v1/workspaces/$FABRIC_WORKSPACE_ID/mirroredDatabases" -H "Authorization: Bearer $FABRIC_TOKEN" | jq -r --arg n "$MIRROR_NAME" 'first(.value[] | select(.displayName==$n) | .id)')
curl -sS -X POST "https://api.fabric.microsoft.com/v1/workspaces/$FABRIC_WORKSPACE_ID/mirroredDatabases/$MIRROR_ID/startMirroring" -H "Authorization: Bearer $FABRIC_TOKEN"
```

---

## Billing for the virtual network data gateway

The virtual network data gateway is billed against your Fabric capacity. This section summarizes how the charges work. For full details, see [Virtual network data gateways capacity consumption](/data-integration/vnet/data-gateway-business-model).

- **Where charges appear.** The gateway consumes capacity units (CUs) from the Fabric capacity that you select as the **License capacity** in [Create the virtual network data gateway](#create-the-virtual-network-data-gateway).
- **How charges are calculated.** The gateway consumes a fixed 4 CUs per gateway member (node) for the time that it's running. Billing is per minute and isn't rounded up. In other words, CU seconds = 4 × uptime in seconds × number of gateway members. For example, one gateway member that runs for 10 minutes consumes 4 × 600 = 2,400 CU seconds.
- **When billing starts.** Creating the gateway and the connection is free. Billing starts when the first query runs or when you test a connection, such as the connection test in [Create the Azure Cosmos DB v2 connection](#create-the-azure-cosmos-db-v2-connection).
- **When billing stops.** The gateway starts automatically when it's needed, and hibernates after the inactivity time that you set when you [created the gateway](#create-the-virtual-network-data-gateway).
- **Related Azure charges.** Azure resources that you create to support the gateway, such as the NAT gateway and public IP address in [Gateway OAuth invalid token error](#gateway-oauth-invalid-token-error), are billed separately by Azure.

To manage costs:

- Use the minimum number of gateway members that you need.
- Set a short inactivity time before hibernation.
- Review usage in the consumption report. In the Fabric portal, select **Manage connections and gateways** > **Virtual network data gateways** > **Consumption report**. For more information, see [View Fabric VNet data gateway capacity usage](/data-integration/vnet/consumption-report-vnet-data-gateways).

::: zone-end

## Verify replication

:::image type="content" source="./media/azure-cosmos-db-private-network/fabric-monitor-replication.png" alt-text="Screenshot of the Fabric Monitor replication page showing replication status as Running with rows replicated." lightbox="./media/azure-cosmos-db-private-network/fabric-monitor-replication.png":::

After you create the mirrored database, verify that replication works:

1. In your Fabric workspace, open the new mirrored database.

1. Under **Monitor replication**, confirm that the status is **Running**.

1. Select **Refresh** about once a minute, and watch the **Rows replicated** column climb for each table until it matches your source containers. Initial replication can take a few minutes to begin, depending on data volume.

::: zone pivot="gateway-path"

Also confirm that the **Details** card shows your source connection GUID and source database. These values are blank if you create the item without a definition, as described in [Create the mirrored database with the Fabric REST API](#create-the-mirrored-database-with-the-fabric-rest-api).

These checks confirm that mirroring is running while Azure Cosmos DB public network access remains disabled. They don't establish the network path used by mirroring traffic.

::: zone-end

## Limitations and considerations

Review the following limitations.

- The target Fabric workspace region must be the same as the source Azure Cosmos DB account region.
- This configuration supports OAuth-based authentication only. Account keys aren't supported.
- The `EnableFabricNetworkAclBypass` capability must be enabled before you configure the network ACL bypass.
- Network ACL configuration is workspace-specific. Authorize each workspace that needs to access the account separately.
- When you use Microsoft Entra ID authentication, ensure that the required RBAC permissions are configured. For more information, see [security limitations](azure-cosmos-db-limitations.md#security-limitations).

::: zone pivot="firewall-path"

If you allow Fabric through the account firewall, the following limitations also apply:

- Add all IPv4 addresses for two service tags: `DataFactory` for your Fabric capacity region, and `PowerQueryOnline` for all regions. If you add only some of the addresses, connections might fail.
- If you use a network security perimeter, also add the `PowerBI` service tag for your Fabric capacity region. Without it, replication fails with a connection error after you create the mirrored database.
- For private endpoint configurations, you must temporarily enable **Selected networks** under Public network access to add Fabric service IPs during the initial mirror setup. After mirroring is established, you can restore your original network settings.
- Configuring containers requires PowerQueryOnline and DataFactory IPs to be allowlisted. If the IP firewall rules aren't in place, container configuration changes are blocked. However, if **Automatically mirror future tables** is enabled, mirroring continues for new containers without issues.
- Creating a new mirrored database on a Network ACL-enabled account requires PowerQueryOnline and DataFactory IPs to be allowlisted. Re-enable the IP firewall rules before creating any new mirror.
- For virtual network configurations, the endpoint rules must remain in place along with the added IP addresses.
- Configuring your public network access can take 5-15 minutes to complete.

::: zone-end

::: zone pivot="gateway-path"

If you use a virtual network data gateway, the following limitations also apply:

- You must create the mirrored database with the Fabric REST API, because the mirroring interface can't use a virtual network data gateway connection.
- The gateway subnet must be a dedicated `/27` or larger subnet that's delegated to `Microsoft.PowerPlatform/vnetaccesslinks`, with line of sight to the account and private DNS resolution.
- The gateway subnet needs outbound access to Microsoft Entra ID for the OAuth sign-in. After March 31, 2026, attach a NAT gateway, because default outbound access is retired.

::: zone-end

## Troubleshooting

If you have trouble connecting to your Azure Cosmos DB account, use the following checks. These commands reuse the variables from [Step 1](#step-1-sign-in-and-define-your-variables).

### Verify the network ACL bypass capability

Confirm that the account has the capability by using the Azure CLI or Azure PowerShell.

#### [Azure CLI](#tab/azure-cli)

```azurecli
az cosmosdb show -g "$RESOURCE_GROUP" -n "$COSMOS_ACCOUNT" --query "capabilities[].name" -o tsv
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
$account = Get-AzCosmosDBAccount -ResourceGroupName $RESOURCE_GROUP -Name $COSMOS_ACCOUNT
$account.Capabilities.Name
```

---

Confirm that `EnableFabricNetworkAclBypass` appears in the output. If the output is empty, the capability isn't enabled.

### Verify the trusted workspace configuration

Confirm that the workspace resource ID is authorized on the account by using the Azure CLI or Azure PowerShell.

#### [Azure CLI](#tab/azure-cli)

```azurecli
az cosmosdb show -g "$RESOURCE_GROUP" -n "$COSMOS_ACCOUNT" --query "networkAclBypassResourceIds" -o tsv
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
$account = Get-AzCosmosDBAccount -ResourceGroupName $RESOURCE_GROUP -Name $COSMOS_ACCOUNT
$account.NetworkAclBypassResourceIds
```

---

Verify that the resource ID has the correct tenant ID and workspace ID. If the output is empty, the Fabric workspace isn't configured.

::: zone pivot="firewall-path"

### Verify IP addresses are correct

Check the following items:

- If Fabric reports *Request originated from IP \<address\> through public internet. This is blocked by your Cosmos DB account firewall settings*, look up that IP address in the Azure Service Tags JSON file to find which service tag it belongs to, and then add that tag's IP ranges.
- Download the latest Azure Service Tags JSON file.
- Confirm you added all IPv4 ranges for DataFactory for your region and **ALL** PowerQueryOnline services.
- If you use a network security perimeter, confirm the inbound rules include `DataFactory.<region>`, `PowerQueryOnline`, and `PowerBI.<region>`, and wait several minutes after any rule change.
- Check that no IP addresses were entered incorrectly.

### Review Azure Cosmos DB firewall settings

- For virtual networks, ensure the endpoint rules are still in place.
- For private endpoints, only restore original network settings after mirror setup completes.

::: zone-end

### Check connection credentials

Account keys aren't supported for mirroring with private networks. Ensure you're using Microsoft Entra ID authentication and verify the required permissions are assigned.

### Check Fabric and Azure regions

Verify both your Fabric workspace region and Azure Cosmos DB account region are the same.

### Review monitoring logs

Check the mirroring replication status for any error messages.

::: zone pivot="gateway-path"

### Gateway OAuth invalid token error

If the connection step fails with the error *OAuth login through the data gateway was unsuccessful. The service returned an invalid token.*, the gateway subnet has no outbound path to Microsoft Entra ID (`login.microsoftonline.com`), so the gateway can't complete the OAuth token exchange. This error usually happens when **Enable private subnet (no default outbound access)** was left selected on the [delegated gateway subnet](#create-the-delegated-gateway-subnet).

To fix the error, give the subnet outbound internet access by attaching a NAT gateway. A NAT gateway also becomes required after March 31, 2026, when default outbound access is retired. In the portal, go to **Virtual network** > **Subnets** > **snet-fabric** > **NAT gateway**. Alternatively, use the Azure CLI or Azure PowerShell. Set `VNET_NAME` and `LOCATION` to match your environment.

#### [Azure CLI](#tab/azure-cli)

```azurecli
VNET_NAME="vnet-<env>"; LOCATION="<region>"
az network public-ip create -g "$RESOURCE_GROUP" -n pip-nat-fabric --sku Standard --allocation-method Static -l "$LOCATION"
az network nat gateway create  -g "$RESOURCE_GROUP" -n nat-fabric --public-ip-addresses pip-nat-fabric -l "$LOCATION"
az network vnet subnet update   -g "$RESOURCE_GROUP" --vnet-name "$VNET_NAME" -n snet-fabric --nat-gateway nat-fabric
```

#### [Azure PowerShell](#tab/azure-powershell)

```azurepowershell
$VNET_NAME = "vnet-<env>"; $LOCATION = "<region>"
$pip = New-AzPublicIpAddress -ResourceGroupName $RESOURCE_GROUP -Name pip-nat-fabric -Location $LOCATION -Sku Standard -AllocationMethod Static
$nat = New-AzNatGateway -ResourceGroupName $RESOURCE_GROUP -Name nat-fabric -Location $LOCATION -Sku Standard -PublicIpAddress $pip
$vnetObj = Get-AzVirtualNetwork -ResourceGroupName $RESOURCE_GROUP -Name $VNET_NAME
($vnetObj.Subnets | Where-Object Name -eq 'snet-fabric').NatGateway = $nat
$vnetObj | Set-AzVirtualNetwork
```

---

After you attach the NAT gateway, retry [creating the connection](#create-the-azure-cosmos-db-v2-connection).

::: zone-end

For more troubleshooting guidance, see [Troubleshooting: Microsoft Fabric mirrored databases from Azure Cosmos DB](azure-cosmos-db-troubleshooting.yml).

## Related content

- [Mirroring Azure Cosmos DB](azure-cosmos-db.md)
- [Tutorial: Configure Microsoft Fabric mirrored database for Azure Cosmos DB](azure-cosmos-db-tutorial.md)
- [Limitations in Microsoft Fabric mirrored databases from Azure Cosmos DB](azure-cosmos-db-limitations.md)
- [What is a virtual network data gateway?](/data-integration/vnet/overview)
- [Create virtual network data gateways](/data-integration/vnet/create-data-gateways)
- [Virtual network data gateways capacity consumption](/data-integration/vnet/data-gateway-business-model)
- [Azure IP Ranges and Service Tags](https://www.microsoft.com/download/details.aspx?id=56519)
- [Configure network access to an Azure Cosmos DB account](/azure/cosmos-db/how-to-configure-firewall)
