---
title: Troubleshoot Common Issues in Fabric Planning
description: Troubleshoot common issues in planning.
ms.date: 10/01/2026
ms.topic: troubleshooting
ai-usage: ai-assisted
ms.search.form: Semantic model not found, Shared cloud connection expired
#customer intent: As a user, I want to troubleshoot common issues that occur when working with Fabric Planning.
---

# Troubleshoot common issues

This article provides troubleshooting guidance for some of the common issues you might face while working in Fabric Planning. For information about known limitations, see [Known limitations in planning](overview-limitations.md).

## Semantic model not found

### Cause

The semantic model linked to the plan item can't be found. It might have been moved, renamed, or deleted.

### Resolution

1. Verify that the semantic model exists in the required workspace in Microsoft Fabric.
1. If it got moved, locate the new workspace and connect to it.

## Insufficient semantic model permissions

If you see error code `SM_CONN_1003`, the error indicates that you don't have sufficient permissions on the semantic model.

To attach a semantic model to a plan, ensure that you have both *Read* and *Build* permissions on the semantic model. If you only need to read data from a semantic model that is already connected to a plan, *Read* permission is sufficient.

### Resolution

Ask the semantic model administrator to grant you *Read* and *Build* permissions on the semantic model, and then try attaching the semantic model to the plan again.

## Related content

To learn more about other error codes and resolutions, see [Error codes and resolutions](./resources/error-codes-and-resolutions.md).

## Shared cloud connection expired

### Cause

The shared cloud connection credentials you created for SQL database in Fabric expired.

### Resolution

The connection owner must reauthenticate the connection by following these steps:

1. In Microsoft Fabric **Home**, go to **Settings > Manage connections and gateways**.
1. Locate the connection, select **More actions** (`···`), then **Settings**.
1. Select **Edit credentials**, reauthenticate, and then select **Save**.
1. Return to the artifact and retry the connection.

## When a shared plan item isn't accessible to a user outside the workspace

### Cause

Users who aren't members of the workspace can't access a shared plan item.

### Resolution

Ensure that you followed all the steps explained in this article: [Share a plan item with users outside the workspace](sharing-plan-artifact.md).

This article explains how to share a plan item with a user who isn't a member of the workspace by using item sharing, specifically focusing on granting access to the semantic model associated with the plan.

## User can't access Fabric SQL database data in PowerTable due to insufficient permissions

A user might be unable to access database data or retrieve table and schema information in PowerTable, even when the Fabric SQL database is shared with them.

### Cause

Sharing a Fabric SQL database with a user grants the **Read** item permission, which allows the user to connect to the database. However, this permission alone doesn't grant access to the database data.

To read database data, the user also needs the appropriate SQL permissions or the **ReadData** item permission. Without the required access, PowerTable might be unable to retrieve the data and metadata it needs to display database records and perform lookups.

### Resolution

Grant the user the required database access by using one of the following methods.

> [!NOTE]
> Share the SQL database in Fabric with the user before configuring SQL permissions. For Option 1, also [create a database user for the Microsoft Entra identity](../../database/sql/authentication.md#create-database-users-for-microsoft-entra-identities) if one doesn't already exist. Sharing the database doesn't create this user object. The role-management UI in Option 2 creates it automatically.

#### Option 1: Grant SELECT permission

Run the following query in the corresponding Fabric SQL database:

```sql
GRANT SELECT TO [mailId];
```

Replace `[mailId]` with the email address of the user you want to share the PowerTable app with.

This grants database-level SELECT permission, allowing the user to read data from all applicable user tables and views in the database.

#### Option 2: Add the user to the `db_datareader` role

1. In the Fabric SQL database, go to **Security** > **Manage SQL security**.
1. Select the **`db_datareader`** role.
1. Select **Manage access**.
1. Add the user by entering their name or email address.
1. Select **Add**.
1. If the user doesn't have Read item permission, select **Share database**, then select **Grant** in the **Grant people access** dialog.
1. Select **Save** to save the role membership.

:::image type="content" source="media/planning-troubleshoot-semantic-model/manage-sql-security.png" alt-text="Screenshot of Fabric SQL database Manage SQL security pane with db_datareader role selected and Manage access button highlighted." lightbox="media/planning-troubleshoot-semantic-model/manage-sql-security.png":::

After you grant the required access, the user can read the database data and access the corresponding table and schema information that PowerTable needs.

> [!NOTE]
> The `db_datareader` role grants read access to all user tables and views in the database. Similarly, the `db_datawriter` role grants insert, update, and delete permissions on all user tables.
>
> If you want to grant write access to PowerTable records, you can add the user to the `db_datawriter` role. However, this grants broader write access than might be necessary.
>
> To follow the principle of least privilege, grant only the required `SELECT`, `INSERT`, `UPDATE`, and `DELETE` permissions on the specific tables that PowerTable uses. Retain the Read item permission for database connectivity and remove broader data access, including ReadData, database-wide SELECT grants, and SQL role memberships that provide broader access. Also check for permissions inherited through group memberships and workspace roles.
