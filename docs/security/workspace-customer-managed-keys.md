---
title: Customer-managed keys for Fabric workspaces
description: Learn how to use workspace customer managed keys to encrypt data-at-rest in your Microsoft Fabric workspace.
author: teddyberco
ms.author: tebercov
ms.topic: how-to
ms.date: 12/09/2026
ai-usage: ai-assisted

#customer intent: As a Microsoft Fabric workspace administrator, I want to use customer-managed keys to encrypt my workspace data at rest.
---

# Customer-managed keys for Fabric workspaces

Microsoft Fabric encrypts all data-at-rest using Microsoft managed keys. With customer-managed keys for Fabric workspaces, you can use your [Azure Key Vault](/azure/key-vault/general/overview) keys to add another layer of protection to the data in your Microsoft Fabric workspaces - including all data in OneLake. A customer-managed key provides greater flexibility, allowing you to manage its rotation, control access, and usage auditing. It also helps organizations meet data governance needs and comply with data protection and encryption standards.

## How customer-managed keys work

All Fabric data stores are encrypted at rest with Microsoft-managed keys. Customer-managed keys use envelope encryption, where a Key Encryption Key (KEK) encrypts a Data Encryption Key (DEK). When using customer-managed keys, the Microsoft managed DEK encrypts your data, and then the DEK is encrypted using your customer-managed KEK. The KEK remains in your key management system. This ensures that customer content in a CMK enabled workspace is protected using your customer-managed keys.

## Enable encryption with customer-managed keys for your workspace

Workspace admins can set up encryption using CMK at the workspace level. Once the workspace admin enables the setting in the portal, all customer content stored in that workspace is encrypted using the specified CMK. CMK integrates with AKV's access policies and role-based access control (RBAC), allowing you flexibility to define granular permissions based on your organization's security model. If you choose to disable CMK encryption later, the workspace reverts to using Microsoft-managed keys. You can also revoke the key at any time and access to the encrypted data is blocked within an hour of revocation. With workspace level granularity and control, you elevate the security of your data in Fabric.

## Supported items

Customer-managed keys are currently supported for the following Fabric items:

* Lakehouse
* Warehouse
* Notebook
* Environment
* Spark Job Definition
* API for GraphQL
* ML model
* Experiment
* Pipeline
* Dataflow
* Copy job
* Industry solutions
* SQL Database
* Mirrored Database
* Eventhouse
* Graph
* Activator
* [Variable library](../cicd/variable-library/variable-library-overview.md)
* [Deployment plan](../cicd/deployment-plan/deployment-plan-overview.md) (preview)

This feature can't be enabled for a workspace that contains unsupported items. When customer-managed key encryption for a Fabric workspace is enabled, only supported items can be created in that workspace. To use unsupported items, create them in a different workspace that doesn't have this feature enabled.

## Configure encryption with customer-managed keys for your workspace

Customer-managed key for Fabric workspaces requires an initial setup. This setup includes enabling the Fabric encryption tenant setting, configuring Azure Key Vault, and granting the Fabric Platform CMK app access to Azure Key Vault. Once the setup is complete, a user with an *admin* [workspace role](../fundamentals/roles-workspaces.md#roles-in-workspaces-in-microsoft-fabric) can enable the feature on the workspace.

### Step 1: Enable the Fabric tenant setting

A [Fabric administrator](../admin/microsoft-fabric-admin.md#power-platform-and-fabric-admin-roles) needs to make sure that the [Apply customer-managed keys](../admin/service-admin-portal-encryption.md) setting is enabled. For more information, see [Encryption tenant setting](../admin/service-admin-portal-encryption.md) article.

### Step 2: Create a Service Principal for the Fabric Platform CMK app

Fabric uses the *Fabric Platform CMK* app to access your Azure Key Vault. For the app to work, a [service principal](/entra/identity-platform/app-objects-and-service-principals?tabs=browser#service-principal-object) must be created for the tenant. This process is performed by a user that has Microsoft Entra ID privileges, such as a [Cloud Application Administrator](/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator).

Follow the instructions in [Create an enterprise application from a multitenant application in Microsoft Entra ID](/entra/identity/enterprise-apps/create-service-principal-cross-tenant) to create a service principal for an application called *Fabric Platform CMK* with app ID *61d6811f-7544-4e75-a1e6-1c59c0383311* in your Microsoft Entra ID tenant.

### Step 3: Configure Azure Key Vault or Managed HSM

Configure Azure Key Vault or Managed HSM so that Fabric can access your key.

#### Azure Key Vault

You need to configure your Key Vault so that Fabric can access it. This step is performed by a user that has Key Vault privileges, such as a [Key Vault Administrator](/azure/role-based-access-control/built-in-roles/security#key-vault-administrator). For more information, see Azure [Security](/azure/role-based-access-control/built-in-roles#security) roles.

1. Open the Azure portal and navigate to your Key Vault. If you don't have Key Vault, follow the instructions in [Create a key vault using the Azure portal](/azure/key-vault/general/quick-create-portal).

2. In your Key Vault, configure the following settings:
    * [Soft delete](/azure/key-vault/general/soft-delete-overview) -  Enabled
    * [Purge protection](/azure/key-vault/general/soft-delete-overview#purge-protection) - Enabled

3. In your Key Vault, open **Access control (IAM)**.

4. From the *Add* dropdown, select **Add Role assignment**.

5. Select the **Members** tab and then click on **Select members**.

6. In the *Select members pane*, search for **Fabric Platform CMK**

7. Select the *Fabric Platform CMK* app and then **Select**.

8. Select the **Role** tab and search for [Key Vault Crypto Service Encryption User](/azure/role-based-access-control/built-in-roles/security#key-vault-crypto-service-encryption-user) or a role that enables *get, wrapkey, and unwrap key* permissions.

9. Select **Key Vault Crypto Service Encryption User**.

10. Select **Review + assign** and then select **Review + assign** to confirm your choice.

#### Azure Managed HSM

Complete these prerequisites for Managed HSM, including when you use EKM:

1. [Provision and activate a Managed HSM](/azure/key-vault/managed-hsm/quick-create-cli).
1. Ensure that soft-delete and purge protection are enabled, as required by the [workspace CMK key requirements](#key-vault-requirements).
1. Grant the *Fabric Platform CMK* service principal from step 2 access by using [Managed HSM local RBAC](/azure/key-vault/managed-hsm/access-control). The [Managed HSM Crypto Service Encryption User](/azure/key-vault/managed-hsm/built-in-roles) role grants permissions to read key metadata and wrap and unwrap keys. Ensure that the role assignment covers the key you configure in step 4.

If you plan to use external key management (EKM), you must complete the workspace CMK prerequisites for your Managed HSM in addition to configuring the EKM Proxy.

### Step 4: Configure your customer-managed key

For Azure Key Vault, follow the instructions in [Create a key vault using the Azure portal](/azure/key-vault/general/quick-create-portal) to create a key.

For Managed HSM, [create a key in Managed HSM](/azure/key-vault/managed-hsm/key-management#create-an-hsm-key).

For Managed HSM with EKM, complete the Managed HSM prerequisites in step 3, then configure the EKM Proxy and [create an external key reference](/azure/key-vault/managed-hsm/external-key-management-key-lifecycle#create-an-external-key-reference).

### Key Vault requirements

Fabric only supports [versionless customer-managed keys](/azure/key-vault/keys/how-to-configure-key-rotation#key-rotation-policy), which are keys in the format `https://{vault-name}.vault.azure.net/{key-type}/{key-name}` for Vaults and `https://{hsm-name}.managedhsm.azure.net/{key-type}/{key-name}` for Managed HSM. Fabric checks the key vault daily for a new version, and uses the latest version available. To avoid having a period where you can't access data in the workspace after a new key is created, wait 24 hours before disabling the older version.

Key Vault and Managed HSM must have both soft-delete and purge protection enabled and the key must be of RSA or RSA-HSM type. The supported key sizes are:

* 2,048 bit
* 3,072 bit
* 4,096 bit

For more information, see [About keys](/azure/key-vault/keys/about-keys).

> [!NOTE]
> 4,096-bit keys aren't supported for SQL database in Microsoft Fabric.

You can also use Azure Key Vaults for which the [firewall setting is enabled](/azure/key-vault/general/network-security#key-vault-firewall-enabled-trusted-services-only). When you disable public access to the Key Vault, you can choose the option to 'Allow Trusted Microsoft Services to bypass this firewall.'

### Use external key management

You can use [Azure Key Vault Managed HSM external key management (EKM)](/azure/key-vault/managed-hsm/external-key-management-overview) with workspace customer-managed keys. With EKM, your key-encryption key remains in an external HSM outside Microsoft infrastructure. Fabric accesses the key through Managed HSM, not directly through your external HSM.

The Managed HSM and the Fabric workspace must be in the same Microsoft Entra tenant. This requirement applies to the Managed HSM resource, not the location of your external HSM.

EKM requires both the Managed HSM CMK prerequisites and an EKM Proxy connected to your external HSM.

In step 5, enter the versionless Managed HSM key identifier, in the format `https://{hsm-name}.managedhsm.azure.net/keys/{key-name}`.

Review the [EKM key lifecycle guidance](/azure/key-vault/managed-hsm/external-key-management-key-lifecycle) and [shared responsibilities](/azure/key-vault/managed-hsm/external-key-management-shared-responsibility) before deployment. You're responsible for the availability, connectivity, and recovery of the external components.

### Step 5: Enable encryption using customer-managed keys

After completing the prerequisites, follow the steps in this section to enable customer-managed keys in your Fabric workspace.

1. From your Fabric workspace, select **Workspace settings**.

1. From the *Workspace settings* pane, select **Encryption**.

1. Enable **Apply customer-managed keys**.

1. In the **Key identifier** field, enter your customer-managed key identifier.

1. Select **Apply**.

Once you complete these steps, your workspace is protected with a customer-managed key. You can review the encryption status *Active, Enable in progress or Failed* in the **Encryption** tab in workspace settings. Items for which encryption is in progress or failed are listed categorically too. The key needs to remain active in the Key Vault while encryption is in progress *(Status: Enable/Disable in progress)*. Refresh the page to view the latest encryption status. If encryption has failed for some items in the workspace, you can retry using a different key.

## Revoke access

To revoke access to data in a workspace that's encrypted using a customer-managed key, revoke the key in the Azure Key Vault. Within 60 minutes from the time the key is revoked, read and write calls to the workspace fail.

You can revoke a customer-managed encryption key by changing the access policy, by changing the permissions on the key vault, or by deleting the key.

To reinstate access, restore access to the customer-managed key in the Key Vault.

> [!NOTE]
> The workspace doesn't automatically revalidate the key for SQL database in Microsoft Fabric. Instead, you must [manually revalidate](../database/sql/encryption.md#inaccessible-customer-managed-key) the CMK to restore access.

## Disable the encryption

To disable encrypting the workspace by using a customer-managed key, go to *Workspace settings* and disable **Apply customer-managed keys**. The workspace remains encrypted by using Microsoft managed keys.

> [!NOTE]
> You can't disable customer-managed keys while encryption for any of the Fabric items in your workspace is in progress. 

## Monitoring

You can track encryption configuration requests for your Fabric workspaces by audit log entries. The following operation names are used in audit logs:

* ApplyWorkspaceEncryption
* DisableWorkspaceEncryption
* GetWorkspaceEncryption

## Considerations and limitations

Before you configure your Fabric workspace with a customer-managed key, consider the following limitations:

* The following data isn't protected with customer-managed keys:

  * All data stored in the Spark Clusters, including data stored in temp disks as part of shuffle or data spills, or RDD caches in a spark application. This data includes all the Spark Jobs from Notebooks, Lakehouses, Spark Job Definitions, Lakehouse Table Load and Maintenance jobs, Shortcut Transforms, and Fabric Materialized View Refresh.
  * Libraries attached as part of environments or added as part of the Spark session customization using magic commands aren't protected
  * Metadata generated when creating a Pipeline and Copy job, such as DB name, table, schema
  * Metadata of ML model and experiment, like the model name, version, metrics
  * Warehouse queries on Object Explored and backend cache, which is evicted after each use

* Mirrored Dataverse and Mirrored Azure Databricks Catalog are not supported in workspaces where customer-managed keys setting is turned on.

* CMK is supported on all [F SKUs](../enterprise/licenses.md). Trial capacities can't be used for encryption using CMK.

* You can turn on CMK for workspaces hosted in BYOK capacities. The same or separate keys can be used to protect both items in a CMK‑enabled workspace and semantic models residing on the BYOK capacity. (preview)

* You can enable CMK by using the Fabric portal or APIs. Workspace administrators can use APIs Assign Workspace Encryption, Get Workspace Encryption, and Reset Workspace Encryption to turn CMK setting on or off and view the CMK status of the workspace. Tenant administrators can use List Workspaces API to get the encryption status of all the workspaces in their tenant.

* CMK can be enabled and disabled for the workspace while the tenant level encryption setting is on. Once the tenant setting is turned off, you can no longer enable CMK for workspaces in that tenant or disable CMK for workspaces that already have CMK turned on in that tenant. Data in workspaces that enabled CMK before the tenant setting was turned off remains encrypted with the customer managed key. Keep the associated key active to be able to unwrap data in that workspace. Disabling CMK setting on your workspace also limits the ability to add a new BYOK key to your tenant.

* Policy set items aren't protected by workspace CMK, even when created in a CMK-enabled workspace. When using Fabric policies, avoid entering sensitive information requiring customer-managed-key protection in the policy set-up fields, such as rule condition or effect values. 

* Activator items in CMK-enabled workspaces support up to 2,000 events per second.

## Related content

* [Security fundamentals](../security/security-fundamentals.md)

* [Microsoft Fabric licenses](../enterprise/licenses.md)
