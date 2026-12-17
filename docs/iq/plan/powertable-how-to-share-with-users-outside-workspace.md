---
title: Share PowerTable with Users Outside the Workspace in Fabric
description: Learn how to share PowerTable with users outside your Fabric workspace. Configure plan access, database sharing, and SQL roles so users can view and edit records.
ms.date: 12/02/2026
ms.topic: how-to
---

# Share PowerTable with users outside the workspace

This article explains how to configure read and write permissions for PowerTable in shared plan items for users outside the workspace and troubleshoot common access issues.

## Sharing a plan item

You can share plan items with users outside the workspace [individually](./sharing-plan-artifact.md) or through [Org Apps](./resources/how-to-create-org-apps.md).

When you add users to a workspace, they get access to all its items based on their assigned workspace role. However, when you share individual items, you must explicitly grant users access to each item and its dependencies.

For a planning sheet within a plan item, users need the necessary semantic model permissions. To learn more about configuring them, see [share plan item to users outside workspace](./sharing-plan-artifact.md) and [row-level security behaviour(RLS) in planning](./core-capabilities/how-to-configure-row-level-security.md).

## Sharing PowerTable with users outside the workspace

Similarly, for a PowerTable sheet in the item, users need the necessary read and write permissions to the database. The following section explains them in detail.

PowerTable uses a Fabric SQL database to store its data. So, in addition to the plan item's access, **users need access to the underlying SQL database** and the permissions required to read and modify records in the PowerTable tables.

To enable PowerTable access for users outside the workspace, grant the following three permissions:

1. [**Share the Plan artifact**](#step-1-share-the-plan-artifact)**:** Grant users access to the plan item that contains the PowerTable sheets.
1. [**Share the Fabric SQL database**](#step-2-share-the-fabric-sql-database)**:** Grant users access to the Fabric SQL database that hosts PowerTable data.
1. [**Grant SQL-level permissions**](#step-3-grant-sql-level-permissions)**:** Grant users the required database-level permissions to read, insert, update, and delete records in the PowerTable tables.

These steps are covered in detail in the following sections.

## Prerequisites

Before you begin, ensure that:

* You have permission to manage access to the plan item and Fabric SQL database.
* The plan artifact contains the PowerTable sheets that you want to share.
* Have an available SQL database in Fabric that hosts PowerTable data.
* You have the necessary permissions to manage database roles.

> [!NOTE]
> Steps 2 and 3 in the following section grant every recipient database-wide permissions so they can read, insert, update, and delete data in all user tables in the SQL database in Fabric that hosts the PowerTable data.
> If you want to configure limited access such as to specific tables, don't follow steps 2 and 3 in the next section. Instead, share the database with only the **Read** item permission and grant SQL permissions on individual tables, as described in [Share data](../../database/sql/share-data.md#share-a-database).

## Permissions to grant for sharing PowerTable

Follow these steps to share PowerTable with users without adding them to the workspace.

### Step 1: Share the plan artifact

First, grant users access to the plan artifact that contains the PowerTable sheets.

1. Open the Fabric workspace that contains the plan.
1. Beside the plan artifact, select **Share**.

    :::image type="content" source="media/powertable-how-to-share-with-users-outside-workspace/share-plan-item.png" alt-text="Screenshot of the Planning-Test Fabric workspace with the Share icon highlighted beside the Plan_108 plan item." lightbox="media/powertable-how-to-share-with-users-outside-workspace/share-plan-item.png":::

1. In the **Create and send link** dialog, select **Specific people can Read**.
1. Enter the names or the email addresses of the persons to share the plan with.
1. Select **Send**.

    :::image type="content" source="media/powertable-how-to-share-with-users-outside-workspace/create-send-link.png" alt-text="Screenshot of the Create and send link dialog for Plan_108 with Specific people can Read selected, Lisa Taylor added, and the Send button highlighted." lightbox="media/powertable-how-to-share-with-users-outside-workspace/create-send-link.png":::

You shared the plan item with the selected users and granted them **Read** permission.

### Step 2: Share the Fabric SQL database

Next, grant users access to the Fabric SQL database that hosts PowerTable data.

1. In the Fabric workspace, locate the Fabric SQL database.
1. Select **Share** next to the database.

    :::image type="content" source="media/powertable-how-to-share-with-users-outside-workspace/share-database.png" alt-text="Screenshot of the Planning-Test Fabric workspace with the Share icon highlighted next to the sql_db_powertable SQL database." lightbox="media/powertable-how-to-share-with-users-outside-workspace/share-database.png":::

1. In the **Grant people access** dialog, enter the user's name or email address.
1. Under **Additional permissions**, enable the following options:
    * **Read all data using SQL database**.
    * **Read all data using SQL analytics endpoint**.
1. Optionally, add a message and enable email notification options.
1. Select **Grant**.

    :::image type="content" source="media/powertable-how-to-share-with-users-outside-workspace/grant-people-access.png" alt-text="Screenshot of the Grant people access dialog for sql_db_powertable with Lisa Taylor added, SQL database and SQL analytics endpoint read options selected, and Grant highlighted." lightbox="media/powertable-how-to-share-with-users-outside-workspace/grant-people-access.png":::

These permissions provide data access through the SQL database. Next, grant the SQL-level permissions required to view or modify PowerTable database records.

### Step 3: Grant SQL-level permissions

Add users to the required database roles to enable them to read and modify PowerTable records.

> [!NOTE]
>
> Complete step 2 before proceeding with step 3. Share the database first, before configuring SQL-level permissions.

1. Open the Fabric SQL database.
1. Go to **Security** and then select **Manage SQL security**.
1. Select `db_datareader` and then select **Manage access**.

    :::image type="content" source="media/powertable-how-to-share-with-users-outside-workspace/data-reader-role.png" alt-text="Screenshot of the Manage SQL security pane in a Fabric SQL database with db_datareader selected and the Manage access button highlighted." lightbox="media/powertable-how-to-share-with-users-outside-workspace/data-reader-role.png":::

1. Add the user's name, select **Add**, and then select **Save** to save the role membership.

    :::image type="content" source="media/powertable-how-to-share-with-users-outside-workspace/add-user-data-reader-role.png" alt-text="Screenshot of the Manage access pane for db_datareader with Lisa Taylor entered in the Add people, groups or apps box and the Add button highlighted." lightbox="media/powertable-how-to-share-with-users-outside-workspace/add-user-data-reader-role.png":::

1. Follow these same steps again to add the same user to the `db_datawriter` role.

> [!NOTE]
> The `db_datareader` role grants read access to every user table in the database, not just the shared PowerTable tables. The `db_datawriter` role grants insert, update, and delete access to every user table. Use these roles only when that database-wide access is intended. To restrict access to specific PowerTable tables, omit the additional read-all permissions in step 2 and [configure granular SQL permissions](../../database/sql/configure-sql-access-controls.md) on only those tables instead of assigning these fixed roles.

After completing these three steps, users should be able to access and edit PowerTable without being workspace members.

You can also configure additional [row-level security (RLS)](./powertable-security/how-to-configure-row-level-security.md) and [column-level security (CLS)](./powertable-security/how-to-configure-column-level-security.md) within PowerTable by using roles and policies.

> [!IMPORTANT]
> PowerTable policies don't restrict direct SQL access. Recipients retain the database permissions granted above outside PowerTable. To enforce row or column restrictions for direct SQL access, [configure SQL access controls](../../database/sql/configure-sql-access-controls.md) in the SQL database in Fabric. If you also grant access to the SQL analytics endpoint, [configure its security separately](../../database/sql/mirroring-secure.md#data-protection-features).

## Troubleshoot PowerTable access issues

Use the following table to identify and resolve common permission issues.

| Issue | Possible cause | Resolution |
|---|---|---|
| User can access the plan, but the PowerTable sheet displays a permissions error | The plan is shared, but the underlying database permissions are incomplete. | Verify [all three access requirements](#sharing-powertable-with-users-outside-the-workspace) independently. Share the SQL database in Fabric and grant the SQL permissions required for the user's intended access. Grant SQL analytics endpoint access only if needed, with endpoint security configured separately. |
| User can view PowerTable data but can't modify records | The user has read permissions but doesn't have write permissions on the database tables. | Add the user to the `db_datawriter` role. Use `db_datawriter` only if the user is authorized to modify every user table in the database, or grant only the required INSERT, UPDATE, or DELETE permissions on the intended PowerTable tables. |
| User receives a permission error when accessing PowerTable through an Org App | One or more dependent resources or permissions aren't shared with the user. | Verify [all three access requirements](#sharing-powertable-with-users-outside-the-workspace), and PowerTable security settings. |
