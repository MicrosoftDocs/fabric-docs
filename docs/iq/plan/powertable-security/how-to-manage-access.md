---
title: Manage Row and Column Access
description: Learn how to configure row and column access permissions in PowerTable to control data security and secure access to table apps.
ms.date: 12/09/2026
ms.topic: how-to
#customer intent: As a user, I want to configure row and column access control in PowerTable so that I can restrict who can view, edit or delete specific data in a table app.
---

# Manage row and column access (Legacy)

In PowerTable, you can control which users can insert, update, or delete records and columns in a shared database by configuring row-level and column-level permissions. This granular access control helps you restrict access to sensitive data and manage what users can modify or delete.

> [!IMPORTANT]
> The legacy **Manage Access** model explained in this article will be deprecated soon. Use the **Roles & Policies** model to configure [row-level security (RLS)](how-to-configure-row-level-security.md) and [column-level security (CLS)](how-to-configure-column-level-security.md) in PowerTable.
>
> If you still want to configure access control by using the legacy **Manage Access** window, follow the steps in this article.
>
> PowerTable supports only one security model at a time. You can't use **Manage Access** and **Roles & Policies** simultaneously. Configuring one model disables the other.

In this article, you learn how to configure row and column access permissions for your PowerTable app by using the legacy Manage Access model. You perform the following tasks:

* Use the **Manage Access** menu to set row and column permissions, allowing or restricting specific users from performing certain actions (add, update, or delete).
* Set up rule-based access to rows and columns to further customize permissions.

To get started, select **Setup** > **Manage Access**.

:::image type="content" source="../media/powertable-security/how-to-manage-access/manage-access.png" alt-text="Screenshot of the Manage Access button in the Setup tab of the menu ribbon." lightbox="../media/powertable-security/how-to-manage-access/manage-access.png":::

## Row access

From the **Row Access** pane, you can complete the following actions.

### Add

In **Row Access**, under the **Add** section, specify who can add rows to the table:

* **No one**: Select this option to prevent users from adding new rows to your table.
* **All users in this workspace**: Select this option to allow everyone in the workspace to add records.
* **Specific users**: Select this option to allow only certain users to add rows. Enter the email addresses of the users or the Microsoft Entra groups you want to grant access to.

:::image type="content" source="../media/powertable-security/how-to-manage-access/row-access.png" alt-text="Screenshot of granting access to specific users in the Row Access settings." lightbox="../media/powertable-security/how-to-manage-access/row-access.png":::

Select **Save** to save and close the window.

### Update

In the **Update** section, specify who has permission to update existing rows:

* **No one**: Choose this option to prevent users from updating rows.
* **All users in this workspace**: Select this option to allow all workspace users to update records.
* **Specific users in this workspace**: Choose this option to allow only certain workspace users to update the rows. Enter the user email addresses or the Microsoft Entra group IDs that you want to allow.
* **Rule-based access**: Select this option to configure rules that specify the conditions under which a user or a Microsoft Entra group can update rows in the table.

:::image type="content" source="../media/powertable-security/how-to-manage-access/update-rows.png" alt-text="Screenshot of setting which users can update existing rows." lightbox="../media/powertable-security/how-to-manage-access/update-rows.png":::

### Add rule

Select **Add Rule**. Enter a name for the rule. Configure the filter criteria for the rule and add the required users. Only designated users can update product records that meet the configured condition.

:::image type="content" source="../media/powertable-security/how-to-manage-access/configure-rule.png" alt-text="Screenshot of configuring the name and conditions for a rule." lightbox="../media/powertable-security/how-to-manage-access/configure-rule.png":::

You can configure multiple conditions and combine them using **And** or **Or**.

:::image type="content" source="../media/powertable-security/how-to-manage-access/and-or.png" alt-text="Screenshot of configuring the filter with the And/Or radio buttons." lightbox="../media/powertable-security/how-to-manage-access/and-or.png":::

You can create multiple rules based on specific criteria and assign the appropriate users to each rule.

:::image type="content" source="../media/powertable-security/how-to-manage-access/rules-per-user.png" alt-text="Screenshot of user permission assignments to specific rules." lightbox="../media/powertable-security/how-to-manage-access/rules-per-user.png":::

When you're done, select **Save**.

### Delete

In the **Delete** section, specify which workspace users can delete rows.

:::image type="content" source="../media/powertable-security/how-to-manage-access/delete-rows.png" alt-text="Screenshot of setting which users can delete existing rows." lightbox="../media/powertable-security/how-to-manage-access/delete-rows.png":::

#### Configure the delete type

Choose whether users can delete rows permanently or perform a soft delete.

Go to **Setup** > **Table Settings** > **Delete settings**.

:::image type="content" source="../media/powertable-security/how-to-manage-access/delete-settings.png" alt-text="Screenshot of accessing the delete settings menu." lightbox="../media/powertable-security/how-to-manage-access/delete-settings.png":::

* **Permanent (Hard Delete)**: If you select this option, the deleted rows are removed from the database permanently.
* **Mark as Deleted (Soft Delete)**: If you select this option, the deleted rows remain in the database but are marked as deleted. When a row is deleted, a specific value is assigned to an existing table column.

    For example, you might assign the value **DELETED** to the **Status** column for the rows that are deleted.

    :::image type="content" source="../media/powertable-security/how-to-manage-access/delete-type.png" alt-text="Screenshot of configuring the settings for different types of delete.":::

Deleting a row doesn't remove the row. Instead, it marks the row as deleted.

:::image type="content" source="../media/powertable-security/how-to-manage-access/deleted-row.png" alt-text="Screenshot showing a row with a Status of DELETED." lightbox="../media/powertable-security/how-to-manage-access/deleted-row.png":::

> [!NOTE]
> In this example, a new column called **Status** was created by using **Add Database Column** to track deleted rows.

#### Show deleted rows

While soft-deleting rows, if you select the **Show Deleted rows** option, the deleted rows appear in a grayed-out format.

When you clear this option, the deleted rows are hidden from the table.

Use the **audit log** to keep track of all changes, including the list of permanently deleted and soft-deleted rows.

:::image type="content" source="../media/powertable-security/how-to-manage-access/audit-log.png" alt-text="Screenshot of the audit log showing deleted and soft-deleted rows." lightbox="../media/powertable-security/how-to-manage-access/audit-log.png":::

### Finish the rule

After configuring the add, update, and delete permissions, select **Save**.

## Column access

Just as you can configure row permissions, you can also set column permissions.

By default, all workspace users who have access to the PowerTable item can view and modify all columns.

To set up access permissions to the columns:

1. Select **Setup** > **Manage Access**.
1. Choose **Column Access**.
1. To set permissions for a column, enter the name or email address of the users to whom you want to provide access in the **Who Can Edit** field.

    :::image type="content" source="../media/powertable-security/how-to-manage-access/column-access.png" alt-text="Screenshot of the Column Access settings allowing specific users to edit specific columns." lightbox="../media/powertable-security/how-to-manage-access/column-access.png":::

1. You can add multiple users. You can also enter the email address of an organizational group or a Microsoft Entra ID group.
1. Clear **Allow Edits** to prevent users from editing specific columns, such as sensitive data or critical information that should remain unchanged. As a best practice, keep the **primary key** field locked so that it can't be edited.
1. Select **Save** to save the settings.

## Related content

For setting advanced database-level permissions, RLS, and CLS, see [Configure row-level security (RLS)](how-to-configure-row-level-security.md) and [Configure column-level security (CLS)](how-to-configure-column-level-security.md).

In addition to access control, you can also [set up approval workflows](../powertable-how-to-configure-approval-workflow.md) so that every change made by a user goes through a review and approval process.
