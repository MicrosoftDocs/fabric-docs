---
title: Configure PowerTable Security for Sheets, Rows, and Columns - Overview
description: Secure PowerTable sheets with granular permissions for sheets, bookmarks, records, and columns. Learn how to configure role-based access in a few steps.
#customer intent: As a PowerTable user, I want to configure security in PowerTable so that I can control who can access sheets, bookmarks, and database records in my plan item.
ms.date: 12/11/2026
ms.topic: overview
---

# Configure security in PowerTable - overview

PowerTable provides granular security controls to manage access to sheets, bookmarks, database tables, rows, and columns. You can configure permissions at the plan item level to control which sheets and bookmarks users can access, and at the database level to control which records and columns they can view or modify.

Use the **Security** tab to configure these permissions. Select **Security** from the plan item toolbar.

:::image type="content" source="../media/powertable-security/how-to-configure-security-overview/select-security.png" alt-text="Screenshot of a PowerTable plan item showing the Security button highlighted in the top toolbar next to Comments and Editing." lightbox="../media/powertable-security/how-to-configure-security-overview/select-security.png":::

## Who can access security settings

You can manage security settings if you're the item owner, workspace admin, member, or an authorized workspace contributor. To learn more, see [Manage workspace security controls](../planning-how-to-manage-security.md#manage-workspace-security-controls).

:::image type="content" source="../media/powertable-security/how-to-configure-security-overview/security-access.png" alt-text="Screenshot of the PowerTable Security page with Security access highlighted, showing the workspace contributor permission option set to Yes." lightbox="../media/powertable-security/how-to-configure-security-overview/security-access.png":::

## Understand security levels in PowerTable

PowerTable provides the following security controls:

| Security control | Description |
|---|---|
| Sheet-level permissions | Control which sheets users can access and whether they can view or edit the sheets. |
| Bookmark security | Restrict access to public bookmarks based on user roles. |
| Row-level security (RLS) | Control which database records users can access and which operations they can perform on those records. |
| Column-level security (CLS) | Control which database columns users can view, unmask, insert, and update. |

> [!IMPORTANT]
>
> These controls address different access requirements. For example, allowing a user to edit a PowerTable sheet doesn't automatically grant unrestricted access to every database record or column. Configure the appropriate database permissions in addition to sheet-level permissions when you need to restrict access to underlying data.

Configure [roles](../planning-how-to-manage-security.md#create-a-role) to manage sheet-level permissions and bookmark security. To configure database RLS or CLS, select the **Roles & Policies Security** model for the required database and [attach policies to roles](how-to-configure-row-level-security.md#create-a-role-and-attach-policies).

## Select a security model

PowerTable supports two security models for configuring database row and column permissions:

* **Manage Access (Legacy)**: The default legacy model. Use it to configure basic row and column permissions for individual tables, such as who can add, update, and delete rows and who can edit columns. This model is planned for deprecation.
* **Roles & Policies Security**: Use this model to configure database-level permissions for a PowerTable sheet through reusable roles and policies. It supports RLS and the column access controls used for CLS.

Choose the security model that meets your requirements before configuring permissions.

To select a security model:

1. Select **Security** from the plan item toolbar.
1. In the window, select the required database under the **PowerTable** section.

    > [!NOTE]
    >
    > A plan item can include several PowerTable sheets with different destination databases. The **PowerTable** section in the security window lists all the destination databases configured for the PowerTable sheets in the current plan item.

1. For the selected database, choose one of the following security models:

    * **Manage Access**: Use the legacy model to configure direct row-level and column-level permissions for individual tables. To learn more, see [Manage access](how-to-manage-access.md).

    * **Roles & Policies Security**: Use this model to configure database-level permissions, RLS, and CLS. To learn more, see [Configure RLS](how-to-configure-row-level-security.md) and [Configure CLS](how-to-configure-column-level-security.md).

    :::image type="content" source="../media/powertable-security/how-to-configure-security-overview/select-security-model.png" alt-text="Screenshot of the PowerTable Security window with sql_db_powertable selected and the Manage Access (Legacy) and Roles & Policies Security options highlighted." lightbox="../media/powertable-security/how-to-configure-security-overview/select-security-model.png":::

1. Select **Save Changes**.

> [!IMPORTANT]
>
> Use **Roles & Policies** model if you want to configure RLS or the column access controls. The permissions configured in **Manage Access (Legacy)** don't apply after you enable **Roles & Policies** security model. The legacy settings become inactive.

## Configure sheet-level permissions

Use sheet-level permissions to control access to the sheets available in a plan item, including planning, intelligence, and PowerTable sheets.

For each sheet, configure one of the following permissions for a role:

| Permission | Description |
|---|---|
| Hidden | Hides the sheet from users assigned to the role. |
| Read | Allows users to view the sheet but prevents them from making changes. |
| Read + Write | Allows users to view and edit values in the sheet. |

By default, users can view and edit all sheets for the selected role. You can configure individual sheets to hide them or make them read-only as required.

To configure sheet-level permissions:

1. Open the **Security** window and select **Roles**.
1. Select the role for which you want to configure sheet permissions.
1. Select the **General** tab.
1. Under **Sheet Visibility**, select the required permission for each sheet.
1. Select **Save Changes**.

    :::image type="content" source="../media/powertable-security/how-to-configure-security-overview/configure-sheet-level-access.png" alt-text="Screenshot of the PowerTable Security window with the General tab open, showing Sheet Visibility permissions and Hidden selected for Dept source table." lightbox="../media/powertable-security/how-to-configure-security-overview/configure-sheet-level-access.png":::

To learn how to create roles and assign them to users, see [Configure row-level security (RLS) in PowerTable](how-to-configure-row-level-security.md#create-a-role-and-attach-policies).

## Configure bookmark security

Use bookmark security to restrict access to **public bookmarks** based on user roles. Assign specific bookmarks to a role so that users assigned to that role can access only the bookmarks permitted for them.

To configure bookmark security:

1. Open the **Security** window and select **Roles**.
1. Select the required role.
1. Under **Bookmark Access**, select the bookmarks that users assigned to the role can access.
1. Select **Save Changes**.

To learn more about bookmarks, see [Save Analysis with Bookmarks](../planning-how-to-add-bookmark.md).

:::image type="content" source="../media/powertable-security/how-to-configure-security-overview/bookmark-access.png" alt-text="Screenshot of the Security window with the Team Member role selected, Salary chosen under Bookmark Access, and the Save Changes button highlighted." lightbox="../media/powertable-security/how-to-configure-security-overview/bookmark-access.png":::

## Configure row-level security (RLS)

Use row-level security (RLS) to restrict access to database records based on roles, policies, and rule conditions.

For example, you can configure a policy to allow users to access only employee records belonging to their department. You can also configure dynamic RLS to retrieve the records associated with the signed-in user by using **User Attributes**.

To configure RLS, select the **Roles & Policies Security** model for the required database, create policies and rules, attach the policies to roles, and assign the roles to users.

For detailed instructions, see [Configure row-level security (RLS) in PowerTable](how-to-configure-row-level-security.md).

## Configure column-level security (CLS)

Use column-level security (CLS) to control which database columns users can view, unmask, insert, and update.

For example, you can hide a *salary* column from a role while allowing users assigned to other roles to view it. You can also configure data masking to hide sensitive values and allow only authorized users to reveal them.

Configure column access separately for each table. You can apply the same permissions to all roles or configure different permissions for specific roles.

For detailed instructions, see [Configure column-level security (CLS) in PowerTable](how-to-configure-column-level-security.md).
