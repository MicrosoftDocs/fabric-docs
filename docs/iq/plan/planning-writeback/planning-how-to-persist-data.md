---
title: Set Up Writeback to Persist Data
description: Learn how to write back data from a planning sheet to your database or data platform. Configure destinations and save planning inputs securely. 
ms.date: 12/01/2026
ms.topic: how-to
#customer intent: As a user, I want to understand and use writeback effectively.
---

# Set up writeback to persist data

Turn your planning models into a live source of truth for the entire enterprise. With Writeback, you can push budgets, forecasts, and scenario adjustments directly to OneLake or SQL databases in Fabric—no rigid schemas or manual IT provisioning required. Tables are generated automatically at runtime, allowing your database structure to scale dynamically on the fly.

## Writeback use cases

Keep planning and analytics data in a single governed environment instead of manually exporting data. Common scenarios include:

* Save budget and forecast inputs directly to the data platform.
* Store scenario  results for further analysis.
* Capture manual adjustments made in planning sheets.
* Synchronize planning data with enterprise data warehouses.

## Prerequisites

Before you begin, ensure you have the following prerequisites:

* The planning sheet contains at least one row or column dimension.
* Assign required permissions to users who perform writeback. To learn more about user permissions, see [Manage security in planning](../planning-how-to-manage-security.md).
* To use OneLake as the writeback destination, enable the corresponding tenant and workspace settings. To learn more about the settings, see [OneLake enablement tenant setting](../onelake-enablement-tenant-setting.md#enable-onelake-storage-for-new-plan-items). These settings apply to new plan items. For existing plan items, also [migrate the item to OneLake](../onelake-enablement-tenant-setting.md#migrate-existing-plan-items-to-onelake).

## Create a writeback destination

Before writing back your planning data, configure a writeback destination, either OneLake or a SQL database in Fabric. Hybrid configurations aren't supported.

1. In the **Writeback** ribbon, select **Add Destination**.
1. Select the **Storage Type**. Based on this selection, your data is saved to a SQL database in Fabric or directly in OneLake.

    > [!NOTE]
    > * This setting is one-time for a planning sheet. When you create subsequent destinations, you aren't prompted to select the storage type.
    >
    > * If you already configured a Fabric SQL database destination and want to switch to OneLake (or vice versa), you must delete all existing destinations before adding a destination of the new type.

    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/select-sql-onelake-destination.png" alt-text="Screenshot of selecting a Fabric SQL or OneLake writeback destination." lightbox="../media/planning-writeback/planning-how-to-persist-data/select-sql-onelake-destination.png":::

1. Configure the Fabric SQL or OneLake destination table and schema.

    ### [Configure a Fabric SQL destination](#tab/fabric-sql-destination)
    
    To add a Fabric SQL destination, follow these steps:
    
    1. Select an existing Fabric SQL database connection or select **+ Create Connection** to create a new one.
    1. Configure the database name:
       * Direct Selection: Choose **Database Item** to select a specific database.
       * Environment-Based: Reference a variable library to automatically adapt database names across different environments (for example, Dev, Test, Prod). To learn more about using variable libraries in writeback, see [Use variables for writeback destinations and connections](../resources/cicd-planning.md#use-variables-for-writeback-destinations-and-connections).
    1. Select the database from the OneLake catalog or select the configured variable. Specify the schema name and table name.
    
        :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/configure-fabric-sql-database-schema-table-name.png" alt-text="Screenshot of entering the schema, database and writeback destination table name." lightbox="../media/planning-writeback/planning-how-to-persist-data/configure-fabric-sql-database-schema-table-name.png":::
    
    ### [OneLake destination](#tab/one-lake-destination)
    
    To add a OneLake destination, enter the schema name and writeback table name.
    
    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/configure-onelake-schema-table-name.png" alt-text="Screenshot of configuring the schema and table name for OneLake destinations." lightbox="../media/planning-writeback/planning-how-to-persist-data/configure-onelake-schema-table-name.png":::
    
    ---
    
1. Under **Decimal Precision**, enter the number of decimal places to retain for numeric columns during writeback.
1. Use **Text Length** to define the maximum length to write back for string columns (for example, length of all string columns = 512) or choose **Custom**.
1. Select **Add** to create the writeback destination.
1. In the **Writeback** ribbon, select **Manage** to view and edit your configured destinations. Any additional destinations you create also appear here.
    
    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/manage-writeback-destinations-option.png" alt-text="Screenshot of the Manage option in the Writeback ribbon for viewing and editing configured writeback destinations." lightbox="../media/planning-writeback/planning-how-to-persist-data/manage-writeback-destinations-option.png":::


## Set the writeback type

Writeback types define both the structure of your target table and how data updates are tracked over time. Choose a row-based (Long) or column-based (Wide) format. Long and Wide update matching rows with current values, while Long with Changes and Wide with Changes write only modified values and retain change history.

1. To configure your writeback structure, in the **Writeback** ribbon, select **WB Type.**
1. Select the information icon for each writeback type to preview the writeback data structure.

    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/select-writeback-type-option.png" alt-text="Screenshot of selecting the writeback type and previewing the data structure." lightbox="../media/planning-writeback/planning-how-to-persist-data/select-writeback-type-option.png":::

    Select one of the following types:

    * Select **Long** to store measures as key-value pairs in a row-based format.
    * Select **Wide** to store measures in a column-based format.
    * Select **Long with Changes**. This format is the same as long format, but tracks only the changed values written back from the planning sheet.
    * Select **Wide with Changes**. This format is the same as wide format, but tracks only the changed values written back from the planning sheet.

## Configure writeback settings

Use writeback settings to configure how data entered in a planning sheet is saved back to the underlying data source. Writeback settings ensure planning data users enter is validated and stored in a format that aligns with the organization's data model. Define the structure, filtering behavior, and data format used when writing planning values to the destination.

To configure writeback settings, go to the **Writeback** ribbon and select **Settings.**

* **General**: Defines the core settings for the writeback operation. For detailed information about general settings for writeback, see [Configure general settings for writeback](./planning-how-to-configure-general-settings.md).
* **Data**: Select the measures to write back and enable auto writeback. To learn more about data settings, see [Configure data settings for writeback](./planning-how-to-configure-data-settings.md).
* **Destinations**: View connection details, edit destination configurations, and delete and reset written back data. To learn more about managing destinations, see [Configure destination settings for writeback](./planning-how-to-configure-destination-settings.md).
* **Advanced**: Use formulas or null checks to validate writeback data. Rename semantic model columns to write them back under different names. To learn more about advanced settings, see [Configure advanced settings for writeback](./planning-how-to-configure-advanced-settings.md).

## Run a writeback

Initiate a writeback to save your planning data including budgets, forecasts, and adjustments directly to your configured destination.

1. Select **Writeback** > **Writeback** to run the operation. A progress notification and final confirmation message keep you updated throughout the process.

    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/trigger-writeback-instance.png" alt-text="Screenshot of selecting Writeback from the Writeback menu to run the operation, with a progress notification displayed." lightbox="../media/planning-writeback/planning-how-to-persist-data/trigger-writeback-instance.png":::

1. If you set your destination storage to Fabric SQL, open the database to query and review your written-back planning data.

    > [!IMPORTANT]
    > **Authorized database access only**
    >
    > Always query your writeback data by using your configured destination database. Don't access or query the internal `__fabric_plan_sys_db` database, as it's reserved strictly for system operations and app storage.

1. After the initial writeback, you can add or remove row or column dimensions as you build your report. You can drop and recreate the table with the updated structure before the next writeback.

    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/writeback-table-mismatch-notification.png" alt-text="Screenshot of the option to drop and writeback table mismatch notification." lightbox="../media/planning-writeback/planning-how-to-persist-data/writeback-table-mismatch-notification.png":::

### Viewing data written back to OneLake

When you write back to OneLake, you can analyze your table in a lakehouse by [creating a OneLake shortcut](../../../onelake/shortcuts/create-onelake-shortcut.md#create-a-shortcut) directly to the destination table. In the **Select a data source type** window, choose the plan item that contains the planning sheet with your writeback destination, and select **Next** to browse its tables.

:::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/select-plan-onelake-catalog.png" alt-text="Screenshot of selecting the plan with the writeback destination as the data source for a OneLake shortcut." lightbox="../media/planning-writeback/planning-how-to-persist-data/select-plan-onelake-catalog.png":::

Select the table to analyze and select **Next**. Verify the details and select **Create**.

:::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/create-onelake-shortcut.png" alt-text="Screenshot of selecting the WB_FORECAST table to create a OneLake shortcut." lightbox="../media/planning-writeback/planning-how-to-persist-data/create-onelake-shortcut.png":::

Review the data written back to OneLake.

:::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/view-writeback-data-destination-table.png" alt-text="Screenshot of the writeback data in the WB_FORECAST destination table in OneLake." lightbox="../media/planning-writeback/planning-how-to-persist-data/view-writeback-data-destination-table.png":::

Writeback captures changes to data input fields and stores the user and timestamp for the most recent update. By using the **Long** writeback type, you can also write back associated comments and notes alongside the planning data.

:::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/last-updated-by-comments-notes-fields.png" alt-text="Screenshot of the last updated, comments and notes fields in the writeback table." lightbox="../media/planning-writeback/planning-how-to-persist-data/last-updated-by-comments-notes-fields.png":::

## View writeback logs

Writeback logs capture comprehensive audit details, including the payload size, execution milestones, total duration, writeback type, and initiating user.

> [!NOTE]
> Existing writeback logs are preserved even when switching your writeback destination storage between OneLake and Fabric SQL.

To view past writeback instances, in the **Writeback** ribbon, select **Logs**.

:::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/view-writeback-log-history.png" alt-text="Screenshot of the writeback logs window that shows the job ID, duration, writeback type, and started by user name." lightbox="../media/planning-writeback/planning-how-to-persist-data/view-writeback-log-history.png":::

Select a particular writeback ID to view detailed information.

:::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/writeback-detailed-log-window.png" alt-text="Screenshot of the detailed writeback log for a selected ID, showing status, duration, filter, writeback type, and started by." lightbox="../media/planning-writeback/planning-how-to-persist-data/writeback-detailed-log-window.png":::

## Dimension ID mapping in writeback

Mapping dimension labels to unique column IDs keeps writeback records clean when labels change. The in-place updates described in this section apply only to **Long** and **Wide** writeback, which update existing matching rows in your destination table. **Long with Changes** and **Wide with Changes** retain change history instead of replacing previous values. To learn more about dimension ID mapping, see [Maintain data integrity with dimension ID mapping](../resources/best-practices/how-to-create-dimension-id-mapping.md). Follow the steps below to link dimension labels to their IDs.

> [!NOTE]
> Your semantic model must include the corresponding ID field before you can map a dimension to it. Configure dimension ID mapping before creating data input fields, adding notes, or applying formatting to the planning sheet.

1. Open the **Data** pane and select the settings icon from the semantic model section.
1. In the **Dimension ID Mapping** tab, set **Key Strategy** to **ID Column**, then choose the matching ID field for your planning sheet dimension. For example, map *Continent_Name* by selecting *Continent_Code* as the ID field.

    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/dimension-id-mapping-configuration.png" alt-text="Screenshot of mapping Continent_name to the Continent_code and setting the key strategy to ID." lightbox="../media/planning-writeback/planning-how-to-persist-data/dimension-id-mapping-configuration.png":::

1. Configure dimension ID mapping for other dimensions in your planning sheet as needed and select **Apply**.
1. In the **Writeback** ribbon, go to **Writeback Settings** > **Data**. Under **Exclude Dimensions for Writeback**, select the dimension label fields mapped to IDs.
1. Write back data to the configured destination table.

    With dimension ID mapping configured, writeback writes the corresponding IDs to the destination even when those ID columns are not displayed in the planning sheet. This keeps your sheet focused on dimensions needed for planning.

    During writeback, the mapped IDs identify unique records so renaming a label updates the existing record instead of creating duplicates. For example, if *Product_name* changes from *Air Conditioner* to *Air Conditioners and Air Coolers*, writeback matches on *Product Code* and updates that record in place.

    :::image type="content" source="../media/planning-writeback/planning-how-to-persist-data/writeback-dimension-mapping-comparison.png" alt-text="Screenshot comparing the writeback data with dimension IDs inserted versus writeback with labels only." lightbox="../media/planning-writeback/planning-how-to-persist-data/writeback-dimension-mapping-comparison.png":::
