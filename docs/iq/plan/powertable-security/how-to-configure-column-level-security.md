---
title: Configure Column-Level Security (CLS) in PowerTable
description: Column-level security in PowerTable lets you control which columns each role can read, unmask, insert, or update. Learn how to configure column access.
#customer intent: As a PowerTable item owner, I want to configure column-level security in PowerTable tables so that each role can view, reveal, insert, and update only the columns it needs.
ms.date: 12/11/2026
ms.topic: how-to
---

# Configure column-level security (CLS) in PowerTable

Use column access to control which columns users can view, unmask, insert, and update in PowerTable tables. You can configure same permissions for all roles or set different permissions for specific roles.

Column access applies to the PowerTable item where you configure it. It doesn't secure columns in semantic models. To secure a semantic model, configure [object-level security (OLS)](../../../security/service-admin-object-level-security.md) for tables and columns and [row-level security (RLS)](../core-capabilities/how-to-configure-row-level-security.md) for rows in the semantic model itself.

For an overview of the security options in PowerTable, see [Configure security in PowerTable](how-to-configure-security-overview.md).

## Prerequisites

You can manage Roles & Policies security settings if you're the item owner, workspace admin, member, or an authorized workspace contributor. For more information, see [Workspace contributors' access control for managing security settings](../planning-how-to-manage-security.md#manage-workspace-security-controls).

Before you configure column access:

1. Identify the database synced with the PowerTable artifact.
1. Identify the users or groups that need access, and the tables and columns they need to work with.
1. Select the **Roles & Policies** security model and configure roles and policies. To learn more, see [Configure row-level security (RLS) in PowerTable](how-to-configure-row-level-security.md#enable-roles--policies-security).
1. Identify the roles you created for RLS, or create new roles for column restrictions.

If you create a role specifically for column restrictions, attach at least one policy to it for the database. Reuse the required RLS policies for users who also need row restrictions. Use a policy without rules only for users who should have unrestricted row access, because an empty policy grants full table access and permissions from multiple roles are combined.

> [!IMPORTANT]
> Column access settings for a role take effect only after you attach a policy for the database to that role.

## Understand column access permissions

Configure the following permissions separately for each column.

| Permission | Description |
|---|---|
| **Read** | Shows the column to users. When you turn off **Read**, PowerTable hides the column and turns off **Allow Unmask**, **Insert**, and **Update** for that column. |
| **Allow Unmask** | Lets users reveal actual values in a masked column, one value at a time. This permission is available only for columns that have [data masking](#configure-data-masking) configured. |
| **Insert** | Lets users enter a value in the column when they add a record. |
| **Update** | Lets users change existing values in the column. |

### Understand how column permissions work

* PowerTable evaluates **Insert** and **Update** separately. For example, you can let users insert records without letting them update existing values.
* When you turn off **Update**, PowerTable shows the column's cells as read-only. If users hover over a read-only cell or try to edit it, PowerTable displays a message that they don't have permission to edit the column.
* When you turn off **Insert** for a mandatory column, users can't insert records in the table.
* Formula columns without an inverse formula, reference columns, and rollup columns don't support **Insert** or **Update** because PowerTable calculates their values.
* When a formula column has an inverse formula, **Insert** and **Update** are available. Users who edit that column also need **Update** permission for the columns that the inverse formula writes to. Otherwise, PowerTable doesn't save the change and displays a message that the user doesn't have permission to update the columns used by the formula.

## Configure column access

Configure column access separately for each table in a database. For each table, choose whether the same permissions apply to all roles or whether you configure permissions for specific roles.

1. On the **PowerTable** toolbar, select **Security**.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/select-security.png" alt-text="Screenshot of the PowerTable toolbar with the Security button highlighted above an employee details table." lightbox="../media/powertable-security/how-to-configure-column-level-security/select-security.png":::

1. Under **PowerTable**, select the database.
1. Select the **Column Access** tab.
1. Under **Select Table**, select the table.
1. Under **Access applies to**, choose how to apply the permissions:
   * **All Roles**: Apply the same column permissions to every role.
   * **Specific Roles**: Configure different column permissions for selected roles.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/select-column-access.png" alt-text="Screenshot of the Column Access tab for sql_db_powertable with Employee Details selected, All Roles chosen, and Read, Insert, and Update toggles per column." lightbox="../media/powertable-security/how-to-configure-column-level-security/select-column-access.png":::

### Configure access for all roles

1. Select **All Roles**.
1. For each column, turn **Read**, **Allow Unmask**, **Insert**, and **Update** on or off.
1. Select **Save Changes**.

### Configure access for specific roles

1. Select **Specific Roles**.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/specific-roles.png" alt-text="Screenshot of the Column Access tab with Specific Roles selected, showing the Item Baseline role's column permissions and the Add Specific Role button." lightbox="../media/powertable-security/how-to-configure-column-level-security/specific-roles.png":::

1. Configure column permissions for the **Item Baseline** default role, if needed. This role appears by default and includes all permissions by default.
1. To configure another role, select **Add Specific Role**, and then select the role.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/add-specific-role.png" alt-text="Screenshot of the Add Specific Role button highlighted with a dropdown listing Item Baseline and Team Member selected and Manager unselected." lightbox="../media/powertable-security/how-to-configure-column-level-security/add-specific-role.png":::

1. Expand the role and turn permissions on or off for each column.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/team-member-role-configuration.png" alt-text="Screenshot of the expanded Team Member role in Column Access, with Read turned off for Salary and Performance Review, and Save Changes highlighted." lightbox="../media/powertable-security/how-to-configure-column-level-security/team-member-role-configuration.png":::

1. Repeat these steps for each role that needs column restrictions.
1. Select **Save Changes**.

Each role appears in its own section. You can use the following options to manage its column settings:

| Option | Description |
|---|---|
| **Copy from another role** | Copies the exact column settings from another role. |
| **Reset to default** | Restores the default settings for all columns in the role. |
| **Delete** | Removes all column settings for the role. |
| **Reset** (in the **Action** column) | Restores the default settings for that column only. |

> [!IMPORTANT]
>
> Roles that you don't add and configure under **Specific Roles** have full access to every column in the table. Add every role that needs column restrictions.

The **Item Baseline** role appears in the list by default, and you can't delete it. Users who don't have any other role receive the column settings of the Item Baseline role. To learn more, see [Default Item Baseline role](how-to-configure-row-level-security.md#configure-the-default-item-baseline-role).

## Configure data masking

Data masking hides part or all of a column's values. Users can work with records without seeing the full sensitive values.

When you configure a mask for a column, it applies to all users. Use the **Allow Unmask** permission to control which users can reveal the actual values.

PowerTable supports the following mask types:

| Mask type | Original value | Masked value |
|---|---|---|
| Full Mask | `176,800.00` | `••••••••` |
| Partial Mask | `Andzelika Juskaite` | `••••elika Juskaite` |
| Email | `andzelika.juskaite@contoso.com` | `a•••••••••••••••••@contoso.com` |
| Phone Number | `+1 555 014 4729` | `+1 ••• ••• 4729` |

To mask a column:

1. Select **Edit** on the column header menu to open the **Edit Column** pane for the column.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/edit-column.png" alt-text="Screenshot of PowerTable with the Email column header menu open and the Edit option highlighted." lightbox="../media/powertable-security/how-to-configure-column-level-security/edit-column.png":::

1. Select the **Display** tab.
1. Under **Data Masking**, select a **Mask Type**.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/select-mask-type.png" alt-text="Screenshot of the PowerTable Edit Column pane for Email with the Display tab selected and the Mask Type list showing None, Full Mask, and Partial Mask." lightbox="../media/powertable-security/how-to-configure-column-level-security/select-mask-type.png":::

1. If you select **Partial Mask**, select the **Position**, enter the number of characters to mask, and select the mask character.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/mask-character.png" alt-text="Screenshot of the PowerTable Edit Column pane for Email with Partial Mask, Position set to First, 10 characters, and the Character list open." lightbox="../media/powertable-security/how-to-configure-column-level-security/mask-character.png":::

1. Select **Save**.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/result-masked-column.png" alt-text="Screenshot of a PowerTable employee grid with the Email column highlighted, showing each address partially masked with dots before the visible domain." lightbox="../media/powertable-security/how-to-configure-column-level-security/result-masked-column.png":::

### Understand how masked columns work

* Users with **Allow Unmask** can reveal one value at a time. To reveal a value, select the eye icon in the cell, double-click the cell, or select the row, open **Manage Record** from the toolbar, and select the masked field. PowerTable doesn't reveal an entire column at once.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/unmask-value.png" alt-text="Screenshot of a PowerTable employee grid with masked Email values and one cell unmasked to show an email address, with its eye icon highlighted." lightbox="../media/powertable-security/how-to-configure-column-level-security/unmask-value.png":::

* Users don't need **Allow Unmask** to update a masked value. When a user without **Allow Unmask** edits a masked cell, the editor opens empty and doesn't show the existing value. If the user doesn't enter a new value, PowerTable keeps the original value.

    :::image type="content" source="../media/powertable-security/how-to-configure-column-level-security/update-masked-value.png" alt-text="Screenshot of a PowerTable employee grid with masked Email values and one Email cell open for editing, showing an empty editor." lightbox="../media/powertable-security/how-to-configure-column-level-security/update-masked-value.png":::

* PowerTable blocks copying, keyword search, and **Find and Replace** on masked columns for all users, including users with **Allow Unmask**.
* Masking controls how PowerTable displays a value, not how calculations use it. A formula column that uses a masked column calculates with the actual value. If the result is also sensitive, mask the formula column or turn off **Read** for it.

## Configure permissions for dependent columns and related tables

Column permissions apply independently to each column, including columns that use values from other columns or tables.

* Formula, lookup, rollup, reference, and relation columns don't inherit permissions from the columns they depend on. Configure permissions for these columns separately.
* Configure column permissions separately for each table. Reference and relation columns don't inherit permissions from the tables they reference.

## Understand how column access applies across PowerTable

PowerTable applies column access wherever users work with table data, not only in the grid.

| Feature | Behavior for users without access |
|---|---|
| **Grid** and **Manage Columns** | PowerTable doesn't show hidden columns. |
| **Filter**, **Sort By**, and **Group By** | PowerTable doesn't list hidden columns. Users without **Allow Unmask** can't filter, sort, or group by masked columns. PowerTable disables saved filters and sort levels that use these columns and doesn't apply them. |
| **Conditional Formatting** | PowerTable disables rules that use hidden columns or masked columns for users without **Allow Unmask**, and doesn't apply them. |
| **Keyword search** and **Find and Replace** | PowerTable doesn't support search, find, or replace for hidden or masked columns. |
| **Formula editor** | PowerTable doesn't suggest or list hidden columns in the formula box. |
| **Forms** | PowerTable doesn't show hidden fields. Users can't change read-only fields and can reveal masked values only with **Allow Unmask**. |
| **Import** | PowerTable applies existing **Insert** and **Update** permissions to newly imported records. |
| **Approvals** | Approvers don't see hidden columns or their values, and PowerTable doesn't show changes to hidden columns in the request. If a request contains only changes to hidden columns, PowerTable disables approval for that approver. |
| **Export** | PowerTable doesn't export hidden columns. |
| **Audit log** | PowerTable doesn't show, count, or search entries on hidden columns. It shows masked values as masked for all users. |
| **Planning sheets** and **intelligence sheets** | PowerTable doesn't list hidden columns under **From Sheets**. Partially masked values are also retained. |

> [!IMPORTANT]
> Column access doesn't apply to semantic models. To secure a semantic model, configure [object-level security (OLS)](../../../security/service-admin-object-level-security.md) for tables and columns and [row-level security (RLS)](../core-capabilities/how-to-configure-row-level-security.md) for rows in the semantic model itself.

## Understand how column access works with multiple roles

When a user has multiple roles, PowerTable combines the policies attached to those roles. The user receives the union of the permissions granted by those roles.

PowerTable evaluates **Read**, **Allow Unmask**, **Insert**, and **Update** separately for each column. A user receives a permission if any assigned role grants it. PowerTable hides a column only when none of the user's roles grants **Read** access to that column.

For example, if one role denies **Read** access to the *Salary* column but another role grants it, a user assigned to both roles can view the *Salary* column.

## Related content

* [Configure row-level security (RLS) in PowerTable](how-to-configure-row-level-security.md).
* [Configure security in PowerTable](how-to-configure-security-overview.md).
