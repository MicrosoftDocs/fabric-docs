---
title: Configure Row-Level Security(RLS) in PowerTable
description: Learn how to configure roles, policies, rules, and user attributes to control access to database records and operations in PowerTable.
#customer intent: As a user, I want to configure roles, policies, and user attributes to control access to data and database operations, so that users can access only the data and rows that are allowed and perform the actions permitted to them.
ms.date: 12/10/2026
ms.topic: how-to
---

# Configure row-level security (RLS) in PowerTable

This article explains how to configure row-level security (RLS) in PowerTable by using roles and policies. You can restrict which database records users can access and which operations they can perform on those records.

You can also use user attributes to apply dynamic RLS based on a signed-in user's identity. For an overview of the available security controls in PowerTable, see [Configure security in PowerTable](how-to-configure-security-overview.md).

## Prerequisites

You can manage roles and policies if you're the item owner, workspace admin, member, or an authorized workspace contributor. To learn more, see [Workspace contributors' access control for managing security settings](../planning-how-to-manage-security.md#manage-workspace-security-controls).

Before you configure RLS, identify:

* The PowerTable sheet and database for which you want to configure access.
* The users or groups that need access.
* The database tables and records that each group needs to access.
* The operations users need to perform, such as reading, inserting, updating, or deleting records.

## Understand roles, policies, and rules

Roles, policies, and rules work together to determine which database records users can access and which operations they can perform:

* **Role**: Groups users who need similar access. You attach one or more policies to a role and assign the role to users.
* **Policy**: Groups one or more rules that define access to database tables.
* **Rule**: Defines the table, the operations users can perform, and any filter conditions that restrict the records users can access.

The following diagram shows how these components relate:

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/row-level-security-diagram.png" alt-text="Diagram of row-level security flow: users are assigned a role, roles have policies, policies contain rules that set table, permissions, and row filters." lightbox="../media/powertable-security/how-to-configure-row-level-security/row-level-security-diagram.png":::

For example, you can create a **Sales Manager** role, attach a **Sales Policy** to it, and define rules that allow users to read and update employee records where the *Department* column is *Sales*. When you assign the role to users, they receive the access defined by the attached policy.

### Understand how SQL permissions and PowerTable security work together

PowerTable permissions provide an extra layer of access control on top of the SQL-level permissions you configure in the database. SQL-level permissions determine which records PowerTable can fetch from the database based on the signed-in user's identity. PowerTable permissions then control what the user can do with those records.

For example, SQL-level permissions might allow PowerTable to fetch a set of records for a user. PowerTable policies and rules can further restrict the user's access to those records by controlling whether the user can **Read**, **Insert**, **Update**, or **Delete** them.

Examples of SQL-level permissions include `SELECT`, `INSERT`, `UPDATE`, and `DELETE` grants, and the `db_datareader` and `db_datawriter` roles. To learn more, see the [PowerTable FAQ](../planning-troubleshoot-semantic-model.md#user-cant-access-fabric-sql-database-data-in-powertable-due-to-insufficient-permissions).

## Enable Roles & Policies Security

Select **Roles & Policies Security** for the database before you create policies and rules.

1. Select **Security** from the plan item toolbar. The **Security** window opens.
1. Under **PowerTable**, select the database connected to the PowerTable sheet.
1. Select **Roles & Policies Security**.

    :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/enable-roles-security.png" alt-text="Screenshot of PowerTable Security window with sql_db_powertable selected and Roles & Policies Security enabled, showing a confirmation that row-level security is on." lightbox="../media/powertable-security/how-to-configure-row-level-security/enable-roles-security.png":::

> [!IMPORTANT]
>
> * Configure security policies separately for each database. Policies you create for a database apply only to the database where you created them and don't apply to other databases in the same plan item.
>
> * Configure security policies for the PowerTable artifact where you want them to apply. Security settings are scoped to that artifact and don't automatically apply to other PowerTable artifacts, even when they use the same database.

After you enable the security model, complete the following tasks:

1. [Create one or more policies](#create-a-policy).
1. [Define rules for each policy](#create-rules-for-a-policy).
1. [Create roles and attach policies](#create-a-role-and-attach-policies).
1. [Assign roles to users](#assign-roles-to-users).

## Create a policy

A policy groups one or more rules that define how users can access database tables.

To create a policy:

1. Select the database, and then select **Add Policy**.
1. Enter a policy name, and then select **Add Policy**.

    :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/add-policy.png" alt-text="Screenshot of the Add Policy dialog with LeadPolicy entered as the policy name and the Add Policy button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/add-policy.png":::

## Create rules for a policy

Create one or more rules in a policy to define the records users can access and the operations they can perform on a table.

To restrict access to a table, add a rule for that table. If you don't add a rule for a table, users have full access to that table through the policy.

To create a rule:

1. Select **Add Rule** within a policy.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/add-rule.png" alt-text="Screenshot of the Policies & Rules tab for sql_db_powertable with LeadPolicy selected and the Add Rule button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/add-rule.png":::

1. Enter a name for the rule.
1. Choose the schema and select the table.
1. Select the required [permissions](#understand-rule-permissions): **Read**, **Insert**, **Update**, or **Delete**.
1. Configure the [filter conditions](#configure-rule-conditions) under **Rules** for the selected table.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/update-delete-rule.png" alt-text="Screenshot of Configure Rule panel with Update and Delete permissions selected and Or filters for Designation contains Executive and Employee ID less than 20." lightbox="../media/powertable-security/how-to-configure-row-level-security/update-delete-rule.png":::

1. Optionally, enter a description for the rule.
1. Select **Save Changes**.

In this example, the rule grants **Update** and **Delete** access to records where the Employee ID is less than 20 **OR** the employee designation contains the term `Executive`.

### Understand rule permissions

PowerTable evaluates the permissions in a rule as follows:

* Selecting **Update** or **Delete** automatically grants **Read** permission.
* You can't combine **Insert** with **Read**, **Update**, **Delete**, or filter conditions in the same rule. When you select **Insert**, the other permissions and rule configuration options are disabled.

    :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/insert-rule.png" alt-text="Screenshot of PowerTable Configure Rule pane with Insert permission selected and a warning that Insert doesn't apply to Read, Update, Delete, or filters." lightbox="../media/powertable-security/how-to-configure-row-level-security/insert-rule.png":::

* To grant **Insert** as well as other permissions, create separate rules in the policy: one for **Insert**, and another for the required **Read**, **Update**, or **Delete** operations on the table.

* PowerTable prevents duplicate permission combinations for the same table within a policy. If a rule with the same permission set already exists for the selected table, PowerTable displays an error.

    :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/flag-duplicate-rule.png" alt-text="Screenshot of PowerTable Configure Rule pane with Update selected and an error that UPDATE permission is already assigned to this table in another rule." lightbox="../media/powertable-security/how-to-configure-row-level-security/flag-duplicate-rule.png":::

* When a policy contains multiple rules for the same table, PowerTable evaluates the rules with an **OR** condition. A user receives access if any applicable rule grants the required permission.

### Configure rule conditions

Configure one or more filter conditions to define the records to which a rule applies.

The rule configuration provides the following options:

| Option | Description |
|---|---|
| **Column** | Select the column to evaluate. Available operators depend on the column's data type. |
| **Operator** | Select the comparison operator. Common operators include **Equals**, **Not Equal**, **Empty**, **Not Empty**, **Is One Of**, and **Is Not One Of**. |
| **Value** | Enter the value to compare with the selected column values. You can also select a user attribute as the value. |
| **Add Filter** | Add another filter condition. |
| **AND/OR** | Combine conditions. **AND** requires all conditions to be true. **OR** requires at least one condition to be true. |
| **Delete** | Remove an individual filter condition. |

The available operators depend on the selected column's data type:

* **Text** columns also support **Contains**, **Does Not Contain**, **Begins With**, and **Ends With**.
* **Numeric** columns also support **Greater Than**, **Greater Than or Equals**, **Less Than**, and **Less Than or Equals**.
* Use **Is One Of** and **Is Not One Of** to compare a column value against a set of values. These operators are useful with user attributes that return multiple values.

> [!NOTE]
> To apply dynamic RLS based on a signed-in user's identity, configure [user attributes](#use-user-attributes-for-dynamic-rls). You can use attributes such as *Employee* or *Manager* in policy rules to retrieve relevant values from related tables and filter records for each user.

## Configure policy bypass mode

Each policy includes a **Bypass Mode** option. When you enable Bypass Mode, PowerTable disables the rules in that policy and grants users assigned to the policy unrestricted access to all tables in the selected database.

Before you enable Bypass Mode, the policy rules are active:

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/before-bypass-mode.png" alt-text="Screenshot of the Policies & Rules tab with MemberPolicy selected, Bypass Mode set to Off, and two active rules for Employee Details." lightbox="../media/powertable-security/how-to-configure-row-level-security/before-bypass-mode.png":::

After you enable Bypass Mode, the policy rules are disabled:

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/after-bypass-mode.png" alt-text="Screenshot of MemberPolicy with Bypass Mode turned on, disabling rule configuration and showing a How Bypass Mode Works panel." lightbox="../media/powertable-security/how-to-configure-row-level-security/after-bypass-mode.png":::

When Bypass Mode is enabled:

* All rules configured in that policy are disabled.
* The rule configuration page is disabled for that policy.
* Users assigned to the policy receive unrestricted access through that policy to all tables in the selected database.
* The bypass policy takes precedence over other PowerTable policies assigned to the user.
* Users can perform **Read**, **Insert**, **Update**, and **Delete** operations through that policy.

Bypass Mode applies only to the policy where you enable it. It doesn't bypass or override SQL-level permissions configured in the database. PowerTable can fetch only the records that the signed-in user is allowed to access through SQL-level permissions.

### Configure unrestricted access for admins

To provide unrestricted access to trusted administrators or superusers, create a separate policy with **Bypass Mode** enabled. Attach the policy to an administrator or superuser role, and assign that role to the required users.

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/configure-superuser.png" alt-text="Screenshot of the Policies & Rules tab with the SuperUser policy selected and Bypass Mode turned on, showing the Bypass Mode Enabled message." lightbox="../media/powertable-security/how-to-configure-row-level-security/configure-superuser.png":::

> [!WARNING]
> Assign a bypass policy only to trusted users who need unrestricted access to the database. Use Bypass Mode when you need to provide unrestricted access without deleting the configured rules. Disable it when unrestricted access is no longer required.

## Use user attributes for dynamic RLS

User attributes connect a user's authentication identity to the data model. You can use attributes such as **User ID** or **Department Name** in policy filter conditions.

You can use user attributes in two ways:

* [**Shared attribute-based access**](#configure-shared-access-by-using-a-user-attribute): Use a mapping table to retrieve a common set of values, such as all *Employee IDs* assigned to the *Sales* and *Marketing* departments. Users assigned the policy receive access to the same set of records.
* [**User-specific dynamic access**](#configure-dynamic-access-based-on-the-signed-in-user): Use the **Logged in User** condition to retrieve values associated with the signed-in user. Each user receives access to the records associated with their identity.

### Create a user attribute

To create a user attribute:

1. Select **User Attributes** for the required database.
1. Select **Add Attribute**. The **Configure User Attribute** pane opens.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/select-user-attribute.png" alt-text="Screenshot of the User Attributes tab for sql_db_powertable with no attributes and the Add Attribute button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/select-user-attribute.png":::

1. Enter an attribute name.
1. Select a return type:
   * **Single**: Returns the first matching value.
   * **Multiple**: Returns all matching values.
   * **Static**: Returns a manually entered value.
1. Select the **Schema**, **Source Table**, and **Output Value**.

   > [!NOTE]
   > * The source table contains the mappings used to retrieve values for the user attribute.
   > * The output value identifies the column whose value or values you want to retrieve from the source table.
   > * For **Static**, enter the value manually.

1. Define one or more rules to determine how the attribute value is retrieved. In this example, the records where the *Department Name* is *Sales* or *Marketing* are retrieved.
1. Optionally, enter a description for the user attribute.
1. Select **Save Changes**.

    :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/user-attribute-configured.png" alt-text="Screenshot of the User Attributes tab showing a Sales and Marketing attribute with Multiple return type, Or rules, and Save Changes highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/user-attribute-configured.png":::

### Configure shared access by using a user attribute

Use this approach when users assigned to a role need access to the same set of records, such as records associated with selected departments.

For example, create a source table that maps departments to Employee IDs.

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/mapping-table.png" alt-text="Screenshot of a PowerTable source table mapping Department Name values such as Sales, Marketing, and IT to Employee IDs." lightbox="../media/powertable-security/how-to-configure-row-level-security/mapping-table.png":::

[Configure a user attribute](#create-a-user-attribute) that returns the Employee IDs assigned to the *Sales* and *Marketing* departments. Then, use the attribute in a policy rule to filter the *Employee Details* table.

To add a user attribute to a policy rule:

1. Configure a rule in **Policies & Rules**.
1. Select the column whose values match the values returned by the user attribute.
1. Select an operator that supports the attribute's return type.
1. In the **Value** box, select the **+** icon, and then select the user attribute.
1. Select **Save Changes**.

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/attach-user-attribute.png" alt-text="Screenshot of Policies & Rules tab showing the RW access rule with Employee ID Is One Of the Sales and Marketing user attribute selected from the + menu." lightbox="../media/powertable-security/how-to-configure-row-level-security/attach-user-attribute.png":::

The configured **Sales and Marketing** user attribute returns the Employee ID values mapped to those departments in the source table. The policy rule uses the returned values to filter the **Employee Details** table. When you attach the policy to a role and assign the role to users, those users receive the permissions defined by the rule for the matching employee records.

The following image illustrates the list of records that the *Sales and Marketing* user attribute retrieves.

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/result-user-attribute.png" alt-text="Screenshot of PowerTable showing seven Sales and Marketing employee records retrieved by the Sales and Marketing user attribute." lightbox="../media/powertable-security/how-to-configure-row-level-security/result-user-attribute.png":::

> [!NOTE]
> When a user attribute has the **Multiple** return type, use only the **Is One Of** and **Is Not One Of** operators.

### Configure dynamic access based on the signed-in user

Use this approach when each user needs access to a different set of records based on their signed-in identity.

For example, you can configure a user attribute to retrieve Employee IDs associated with the signed-in user's email address.

To configure user-specific dynamic access:

1. Select **User Attributes** > **Add Attribute**.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/add-dynamic-attribute.png" alt-text="Screenshot of the Security page for sql_db_powertable with the User Attributes tab and Add Attribute button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/add-dynamic-attribute.png":::

1. Enter a name, and select the schema, source table, and output value.
1. Select the **Email** column.
1. Select the **Equals** operator.
1. In the **Value** box, select the **+** icon, and then select **Logged in User**.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/configure-dynamic-user-attribute.png" alt-text="Screenshot of the Configure User Attribute pane with a rule where User Email ID equals Logged in User, with the add icon and Save Changes button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/configure-dynamic-user-attribute.png":::

1. Select **Save Changes**. The user attribute retrieves Employee IDs associated with the signed-in user's email address.
1. Go to **Policies & Rules**, and attach the user attribute to a policy rule.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/attach-dynamic-attribute.png" alt-text="Screenshot of PowerTable Policies & Rules tab with MemberPolicy selected, a Dynamic RLS RW rule where Employee ID is one of Dynamic access, and Save Changes highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/attach-dynamic-attribute.png":::

When you [attach the policy to a role](#create-a-role-and-attach-policies) and [assign the role to users](#assign-roles-to-users), PowerTable retrieves the Employee ID values associated with each signed-in user's email address from the source table. The policy rule uses those values to filter the *Employee Details* table, so each user can access only the records associated with their identity.

The following example shows *Dept source table* configured with the user to employee ID mappings.

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/user-attribute-source-table.png" alt-text="Screenshot of PowerTable Dept source table mapping Department Name, Employee ID, and User Email ID, with Andzelika Juskaite's rows marked by red brackets." lightbox="../media/powertable-security/how-to-configure-row-level-security/user-attribute-source-table.png":::

When a user named *Andzelika Juskaite* signs in, PowerTable retrieves the Employee IDs mapped to her email address in the source table. Then, it uses the retrieved Employee IDs to filter the *Employee Details* table. The user can access only the records that match those IDs:

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/result-dynamic-attribute.png" alt-text="Screenshot of PowerTable Employee Details grid showing only rows for Andzelika Juskaite's assigned Employee IDs after the dynamic attribute policy is applied." lightbox="../media/powertable-security/how-to-configure-row-level-security/result-dynamic-attribute.png":::

## Create a role and attach policies

A role groups users who need similar access. Attach one or more policies to a role, and then assign the role to users. Users receive the permissions defined by the policies attached to their assigned roles.

To create a role and attach policies:

1. Select **Roles** from the left pane.
1. Select **Add Roles**.
1. Enter a **Role Name**, and then select **Add**.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/add-role.png" alt-text="Screenshot of the Add Role dialog in Security settings with Team Member entered as the role name and the Add button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/add-role.png":::

1. Select the role, and then select the **PowerTable** tab. The window lists the databases configured in the current item.
1. For the required database, select **Attach Policy**, and then select one or more policies.
1. Select **Save Changes**.

    :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/attach-policy-role.png" alt-text="Screenshot of PowerTable Security settings with the Team Member role selected, the Attach Policy menu showing MemberPolicy and S&M policies checked, and Save Changes highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/attach-policy-role.png":::

## Configure the default item baseline role

Users who don't have an assigned role inherit the permissions configured for the **Item Baseline** role. The Item Baseline role is the default system role and grants full access by default.

To restrict the default access:

1. Select **Item Baseline** under **Roles**.
1. Select the **PowerTable** tab.
1. Select **Restrict with Policy**.
1. Select **Attach Policy**, and then select one or more policies.
1. Select **Save Changes**.

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/item-baseline-policy-configuration.png" alt-text="Screenshot of the PowerTable tab with Item Baseline selected, Restrict with Policy checked, and MemberPolicy chosen in the Attach Policy dropdown." lightbox="../media/powertable-security/how-to-configure-row-level-security/item-baseline-policy-configuration.png":::

> [!IMPORTANT]
> Review the item baseline role to ensure users who don't have another role receive only the access they need. You can also configure sheet-level permissions for the role. For more information, see [Configure security in PowerTable](how-to-configure-security-overview.md#configure-sheet-level-permissions).

### Rename a role

To rename a role:

1. In **Roles**, select the role.
1. Select the **Edit** icon.
1. Enter a new role name, and then select **Update**.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/edit-role.png" alt-text="Screenshot of the Security Roles page showing the Edit icon on Team Member and the Update Role dialog with the Update button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/edit-role.png":::

Renaming a role changes only its name. The configured permissions remain unchanged.

### Delete a role

To delete a role:

1. In **Roles**, select the role.
1. Select the **Delete** icon.
1. Confirm the deletion.

   :::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/delete-role.png" alt-text="Screenshot of the Security Roles page with the Delete icon highlighted on the Team Member role card." :::

You can't rename or delete the Item Baseline role.

## Assign roles to users

After you create roles and attach policies, assign the roles to users.

To assign roles to users:

1. Select **Users** from the left pane.
1. Select **Assign Role**.
1. Select one or more users from the **Users** list.
1. Select one or more roles from the **Roles** list.
1. Select **Add**.

:::image type="content" source="../media/powertable-security/how-to-configure-row-level-security/add-user-role.png" alt-text="Screenshot of the Add Users dialog with two users selected, the Team Member role chosen, and the Add button highlighted." lightbox="../media/powertable-security/how-to-configure-row-level-security/add-user-role.png":::

## Understand how multiple roles work

When a user is assigned multiple roles, PowerTable combines the policies attached to those roles. It takes the union of the permissions granted by the applicable policies, and the highest effective permission determines the user's access.

Rules within a single policy aren't allowed to overlap. When PowerTable combines multiple policies, it evaluates the permissions across those policies and applies the union of the access they grant.

For example, if one policy grants **Insert** access to a table and another policy grants **Update** access to records that match a filter condition, the user receives the combined permissions. The user can insert records and update the records allowed by the second policy, subject to the SQL-level permissions available to the signed-in user.

## Related content

* [Configure security in PowerTable](how-to-configure-security-overview.md).
* [Configure column-level security (CLS) in PowerTable](how-to-configure-column-level-security.md).
* [Manage access in PowerTable](how-to-manage-access.md).
