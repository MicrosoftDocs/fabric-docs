---
title: Azure SQL Managed Instance CDC connector for Fabric event streams
description: Provides the common content for configuring an Azure SQL Managed Instance Change Data Capture (CDC) connector for Fabric event streams and Real-Time hub.
ms.reviewer: xujiang2
ms.author: xujiang2
author: xujxu
ms.topic: include
ms.date: 12/07/2026
---

Ingest change data from Azure SQL Managed Instance databases with automatic table schema registration via CDC into Eventstream.

> [!NOTE]
> **DeltaFlow (Preview)**: When you select **Analytics-ready events & auto-updated schema** in the schema handling step, DeltaFlow transforms raw Debezium CDC events into analytics-ready streams that mirror your source table structure. DeltaFlow also automates destination table creation and schema evolution handling.

1. On the **Connect** page, select **New connection**.

    :::image type="content" source="media/azure-sql-managed-instance-cdc-source-connector/new-connection.png" alt-text="Screenshot that shows the selection of New connection link on the Connect page." lightbox="media/azure-sql-managed-instance-cdc-source-connector/new-connection.png":::    
1. In the **Connection settings** section, enter the following values for your Azure SQL Managed Instance:
    - **Server:** Enter the Endpoint from the Azure portal, replacing the comma between the host and port with a colon. For example, if your Endpoint is `xxxxx.public.xxxxxx.database.windows.net,3342`, then you should enter `xxxxx.public.xxxxxx.database.windows.net:3342` in the **Server** field. 

        :::image type="content" source="media/azure-sql-managed-instance-cdc-source-connector/networking-endpoint.png" alt-text="Screenshot that shows the Networking page with Endpoint information." lightbox="media/azure-sql-managed-instance-cdc-source-connector/networking-endpoint.png":::    
    - **Database:** Enter the name of the database you want to connect to within your Azure SQL Managed Instance.
   
        :::image type="content" source="media/azure-sql-managed-instance-cdc-source-connector/connection-settings.png" alt-text="Screenshot that shows the Connection settings section of the Connect page.":::        
1. Scroll down, and in the **Connection credentials** section, follow these steps.
    - For **Connection name**, enter a name for the connection.
    - For **Authentication kind**, select **Basic**.
    
        > [!NOTE]
        > Currently, Fabric Eventstream supports only **Basic** authentication.
    - Enter **Username** and **Password** for the Azure SQL Managed Instance.

1. Select **Connect** at the bottom of the page.
1. Now, on the **Connect** page, select **All tables**, or **Enter table name(s)**. If you select the latter, specify tables using a comma-separated list of full table identifiers (`schemaName.tableName`) or valid regular expressions. For example:  

    - Use `dbo.test.*` to select all tables whose names start with `dbo.test`.  
    - Use `dbo\.(test1|test2)` to select `dbo.test1` and `dbo.test2`.  

    You can combine both formats in the list. The total character limit for the entire entry is **102,400** characters.
1. You can expand **Advanced settings** to access more configuration options for the Azure SQL MI DB CDC source:

    - **Decimal handling mode**: Specifies how the connector handles `DECIMAL` and `NUMERIC` column values:
        - `Precise`: Represents values using exact decimal types (for example, Java `BigDecimal`) to ensure full precision and accuracy in data representation.
        - `Double`: Converts values to double-precision floating-point numbers. This option improves usability and performance but might result in a loss of precision.
        - `String`: Encodes values as formatted strings. This option makes them easy to consume in downstream systems but loses semantic information about the original numeric type.
    - **Snapshot mode**: Specify the criteria for performing a snapshot when the connector starts:
        - `Initial`: The connector runs a snapshot of the database the first time it starts, or if an earlier snapshot didn't complete. After the snapshot completes, the connector begins to stream event records for subsequent database changes. When the connector restarts, it resumes streaming from where it stopped instead of running a new snapshot.
        - `InitialOnly`: The connector runs a snapshot of the database and stops before it streams any change event records. It doesn't capture any subsequent change events.
        - `NoData`: The connector captures only the structure (schema) of all relevant tables, but not any table data. Select this option if you don't need a consistent snapshot of the data, but you need only the changes that happen after the connector starts.
    - **Column exclude list**: Specifies a comma-separated list of regular expressions that match the fully qualified names of columns to exclude from change event values. Use the form `schemaName.tableName.columnName`. Each expression must match the entire column name, not a substring. Primary key columns are always included in the event's key, even if you exclude them from the value.
    - **Database applicationIntent**: Determines how a SQL Server Always On availability group routes the connection:
        - `ReadWrite`: Connects to the primary replica. Use this option if the connection needs to perform both read and write operations.
        - `ReadOnly`: Requests a read-only connection. If a readable secondary replica is available, the connection is routed to it instead of the primary replica. For Azure SQL Database and Azure SQL Managed Instance, this routing requires [read scale-out](/azure/azure-sql/database/read-scale-out). For SQL Server, it requires an Always On availability group listener with [read-only routing](/sql/database-engine/availability-groups/windows/configure-read-only-routing-for-an-availability-group-sql-server) configured. Change data capture must be enabled on the primary replica.
    - **Heartbeat interval (ms)**: Specifies the interval, in milliseconds, between heartbeat messages. Enter `0` to disable heartbeat messages, or leave it blank to use the connector default. The value must be a whole number from 0 to 2,147,483,647.
    - **Store schema history only for captured tables**: When set to `True`, the schema history stores data definition language (DDL) statements only for the tables that you select for capture, which reduces memory use. If you add tables to capture later, you might need a new snapshot because earlier schema changes for those tables weren't recorded.
    - **Heartbeat action query**: Specifies a query that the connector runs on the source database when it sends a heartbeat message.
    - **Snapshot select statement override**: Specifies the table rows to include in a snapshot. Use this setting if you want a snapshot to include only a subset of the rows in a table. Select **Add**, and then enter the fully qualified table name in **Table** (for example, `dbo.table`) and a `SELECT` statement in **Select statement** (for example, `SELECT * FROM dbo.table WHERE id < 999`). This setting affects snapshots only. It doesn't apply to events that the connector reads from the log.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).

### Schema handling page

1. In the **Schema handling** step, choose one of the following options:

    - **Analytics-ready events & auto-updated schema (DeltaFlow Preview)**: The connector transforms raw CDC events into analytics-ready streams that mirror your source table structure. DeltaFlow enriches events with metadata such as change type (insert, update, or delete) and timestamps, and automatically manages destination tables and schema evolution.
    - **Raw CDC events**: The connector ingests and makes available the raw CDC events. Optionally, the connector can autodiscover table schemas and register them in the schema registry. Use this option when you want schema awareness without DeltaFlow transformation.

    > [!NOTE]
    > The following screenshot shows Azure SQL Database CDC. The schema handling options are the same for all supported CDC source connectors.

    :::image type="content" source="./media/azure-sql-database-cdc-source-connector/enable-schema-handling.gif" alt-text="Screenshot showing the schema handling step with DeltaFlow and Raw CDC event options for a CDC source connector." lightbox="./media/azure-sql-database-cdc-source-connector/enable-schema-handling.gif":::

1. Enable **event schema association**.
1. For **Workspace**, select a Fabric workspace for the schema set.
1. For **Schema set**, **+ Create** is selected by default, which creates a new schema set. You can change it to select an existing event schema set.
1. If you selected the **+ Create** option in the previous step, enter a name for the schema set.
1. On the **Review + connect** page, review the summary, and then select **Add** (Eventstream) or **Connect** (Real-Time hub).

    :::image type="content" source="media/azure-sql-managed-instance-cdc-source-connector/review-add.png" alt-text="Screenshot that shows the selection of the Add button." lightbox="media/azure-sql-managed-instance-cdc-source-connector/review-add.png"::: 

    For all tables or selected tables in the Azure SQL Managed Instance database, the connector autodiscovers and creates schemas, and registers them with the schema registry.

### DeltaFlow: Analytics-ready event transformation (Preview)

When you enable **Analytics-ready events & auto-updated schema** (DeltaFlow), the connector provides the following capabilities:

- **Analytics-ready event shape**: Raw Debezium CDC events are transformed into a tabular format that mirrors the source table structure. Events are enriched with metadata columns including the change type (`insert`, `update`, or `delete`) and the event timestamp.
- **Automatic destination table management**: When you route DeltaFlow-enabled streams to a supported destination like an eventhouse, destination tables are automatically created to match the source table schema. You don't need to manually create or configure destination tables.
- **Schema evolution handling**: When source database tables change (for example, new columns are added or tables are created), DeltaFlow automatically detects the changes, updates the registered schemas, and adjusts the destination tables accordingly. This option minimizes manual intervention caused by schema changes.

> [!NOTE]
> DeltaFlow (Preview) is currently supported with Azure SQL Database CDC, Azure SQL Managed Instance CDC, SQL Server on VM CDC, and PostgreSQL CDC source connectors.

For details on how DeltaFlow transforms raw CDC events into analytics-ready output, including operation types and metadata columns, see [DeltaFlow output transformation](../../delta-flow-output-transformation.md).

