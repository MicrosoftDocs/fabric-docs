---
title: Grant Read Access to OneLake Writeback Data
description: OneLake writeback data has no default read access. Learn how to assign read permissions with OneLake Security roles and start consuming your planning data.
#customer intent: As a workspace admin, I want to grant read access to OneLake writeback data so that my team can use it to analyze data.
ms.date: 11/27/2026
ms.topic: how-to
---

# Secure OneLake writeback data

When you perform a writeback from a planning sheet to OneLake, the data is saved directly inside your workspace's OneLake catalog. To ensure data privacy and governance, OneLake writeback uses an explicit permission model: no users (including the author of the writeback) have read access to the written data by default.

To consume, view, or connect to writeback data in external artifacts, workspace administrators or users with edit permissions must explicitly grant read access using OneLake Security. To learn more about OneLake security, see [Create and manage OneLake security roles](/fabric/onelake/security/create-manage-roles).

## How OneLake writeback security works

* Isolated execution context: When a writeback is triggered, the planning artifact writes data using internal application-level permissions—it does not use the executing user's personal identity or authorization context.
* Default read restriction: By default, writeback destination folders and tables inherit strict zero-read permissions. Even if you triggered the writeback operation, attempting to create a semantic model or lakehouse shortcut without explicit access results in an authorization error (*"Not authorized to perform the current operation"*).
* Granular role-based access: Read permissions are managed by creating customized roles within the artifact's OneLake Security configuration.

## Assigning read permissions

Admins, members, or the owner of the planning artifact can configure roles and grant read permissions to other users or to themselves.

### Step 1: Create a role

1. Open the planning artifact and navigate **Security** > **OneLake writeback data access** > **Set up access**.
1. Accept the notification for turning on OneLake security.
1. In the **OneLake security** window, select **Create role**.
1. Enter a Role Name (for example, *ReadOneLakeWBProductHist*).
1. Select **Next**.

    > [!NOTE]
    > Permissions for writeback data are strictly restricted to Read mode by default.

    :::image type="content" source="media/planning-how-to-manage-onelake-security/create-onelake-security-role.png" alt-text="Screenshot of the New role pane with role name ReadOneLakeWBProductHist, Grant role type selected, and Read permission checked." lightbox="media/planning-how-to-manage-onelake-security/create-onelake-security-role.png":::

    When accessing the OneLake Security tab for an artifact that does not yet have any roles assigned, an error toast displaying *"Failed to load folders"* may appear.
   
    Cause: The system attempts to read table metadata upon opening the security configuration tab. Because no default read role exists for the user yet, the metadata call fails.
   
    Workaround: Create a temporary role that grants you read access to all data, save it, and reopen the security tab to load the full table tree. If you need access only to selected tables, restrict the temporary role to those tables, or create a narrower role and delete the temporary role. Creating a narrower role alone doesn't remove the temporary role's grant of access to all data.


### Step 2: Select tables

Choose the specific data scope for the role:

* **All Data**: Grants read access to all written tables and folders across all sheets in the plan.
* **Selected data**: Select individual tables or destinations to grant targeted access to a subset of data.

If you are granting access to specific tables only, select **Edit**. Expand the **Tables** directory to view the configured writeback destination tables, then select individual tables that the role can read.

:::image type="content" source="media/planning-how-to-manage-onelake-security/select-tables-role-access.png" alt-text="Screenshot of selecting the WB_PRODUCT_HIST and FACT_SHIPPING_EXPENSE tables in the edit data window." lightbox="media/planning-how-to-manage-onelake-security/select-tables-role-access.png":::

### Step 3: Add members or set advanced rules

You can assign users to a role using two methods:

* Direct assignment: Manually search for and add specific user accounts or user groups to the member list.
* Advanced configuration (Inherited workspace or item access): When you select Advanced configuration and choose a permission group, you add any user in the Fabric workspace who has all the selected permissions. The role's virtual membership adjusts dynamically based on the users' Fabric item permissions. When someone gains or loses the permission, they join or leave the group.

:::image type="content" source="media/planning-how-to-manage-onelake-security/add-members-virtual-groups-roles.png" alt-text="Screenshot of adding the Write permission group to the OneLake security role." lightbox="media/planning-how-to-manage-onelake-security/add-members-virtual-groups-roles.png":::

If you used **Advanced configuration**, select **Add** to confirm the permission groups. Select **Create** to save the new role.


## Consuming OneLake writeback data

Once read permissions are granted, users can consume the writeback tables in several ways across Microsoft Fabric:

* Semantic models: Create a direct semantic model on OneLake catalog items to build reports.
* Lakehouse shortcuts: Create internal OneLake shortcuts inside a lakehouse to integrate writeback tables directly into your data pipelines or notebooks.
* REST APIs: Use public endpoints to programmatically extract writeback data.

## Related content

* [Set up writeback to persist data](planning-writeback/planning-how-to-persist-data.md)
