---
title: PostgreSQL CDC connector for Fabric event streams
description: The include file has the common content for configuring a PostgreSQL Change Data Capture (CDC) connector for Fabric event streams and Real-Time hub.
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
ms.topic: include
ms.custom: sfi-image-nochange
ms.date: 12/07/2026
---

Ingest change data from PostgreSQL databases with automatic table schema registration via CDC into Eventstream.

> [!NOTE]
> **DeltaFlow (Preview)**: When you select **Analytics-ready events & auto-updated schema** in the schema handling step, DeltaFlow transforms raw Debezium CDC events into analytics-ready streams that mirror your source table structure. DeltaFlow also automates destination table creation and schema evolution handling.

1. On the **Connect** page, select **New connection**.

    :::image type="content" source="media/postgresql-database-cdc-source-connector/new-connection-link.png" alt-text="Screenshot that shows the Connect page for a PostgreSQL database with New connection link highlighted.":::
1. In the **Connection settings** section, enter the following information.

   - **Server**: The server address of your PostgreSQL database, for example *my-pgsql-server.postgres.database.azure.com*.
   - **Database**: The database name, for example *my_database*.

        :::image type="content" source="media/postgresql-database-cdc-source-connector/connection-settings.png" alt-text="Screenshot that shows the Connection settings section for the PostgreSQL database connector.":::
    - **Connection name**: Enter a name for the connection.
    - **Authentication kind**, Select **Basic** and enter your **Username** and **Password** for the database.
        > [!NOTE]
        > Currently, Fabric event streams support only **Basic** authentication.
    - Select **Connect** to complete the connection settings.
        :::image type="content" source="media/postgresql-database-cdc-source-connector/connect.png" alt-text="Screenshot that shows the Connection credentials section for the PostgreSQL database connector.":::

1. **Port**: Enter the port number of your server. Default value is **5432**. If your selected cloud connection is configured in **Manage connections and gateways**, ensure that the port number matches the one set there. If they don't match, the port number in cloud connection in **Manage connections and gateways** take precedence.

1. You can choose between two options when capturing changes from database tables:
    - **All tables**: Capture changes from every table in the database.
    - **Enter table name(s)**: Allows you to specify a subset of tables using a comma-separated list. You can use either: full table identifiers in the format `schemaName.tableName` or valid regular expressions.
    Examples:
    - `dbo.test.*`: Select all tables whose names start with `test` in the `dbo` schema.
    - `dbo\.(test1|test2)`: Select `dbo.test1` and `dbo.test2`.

    You can combine both formats in the list. The total character limit for the entire entry is **102,400** characters.

1. **Slot name (optional)**: Enter the name of the PostgreSQL logical decoding slot that was created for streaming changes from a particular plug-in for a particular database/schema. The server uses this slot to stream events to Eventstream streaming connector. It must contain only lowercase letters, numbers, and underscores.
    - If not specified, a GUID is used to create the slot, requiring the appropriate database permissions.
    - If a specified slot name exists, the connector uses it directly.

1. Expand **Advanced settings** to access more configuration options for the PostgreSQL Database CDC source:
    - **Publication name**: Specifies the name of the PostgreSQL logical replication publication to use. This value must match an existing publication in the database, or it's automatically created depending on the autocreate mode. Default value: `dbz_publication`.

        > [!NOTE]
        > To create the publication, the connector user needs `CREATE` privilege on the database and ownership of the captured tables. If the connector creates the publication in **All tables** mode, the user also needs superuser permissions. To avoid permission issues, create the publication manually before you start the connector for the first time.

    - **Publication auto-create mode**: Controls whether and how the publication is automatically created. Options include:
        - `Filtered` (default): If the specified publication doesn't exist, the connector creates one that includes only the selected tables (as specified in the table include list). If the publication exists, the connector updates it to include only the selected tables, which requires the connector user to own the publication. If the existing publication was created with `FOR ALL TABLES`, the connector can't update it and fails to start.
        - `Disabled`: The connector doesn't create a publication. If the specified publication is missing, the connector throws an exception and stops. In this case, the publication must be manually created in the database. Use this option if you manage the publication yourself and don't want the connector to change it.
        - `All tables`: If the specified publication exists, the connector uses it. If it doesn't exist, the connector creates one that includes all tables in the database.

        For more information, see the [Debezium documentation on publication autocreate mode](https://debezium.io/documentation/reference/3.1/connectors/postgresql.html#postgresql-publication-autocreate-mode)

    - **Decimal handling mode**: Specifies how the connector handles PostgreSQL `DECIMAL` and `NUMERIC` column values:
        - `Precise`: Represents values using exact decimal types (for example, Java `BigDecimal`) to ensure full precision and accuracy in data representation.
        - `Double`: Converts values to double-precision floating-point numbers. This option improves usability and performance but can result in a loss of precision.
        - `String`: Encodes values as formatted strings. This option makes them easy to consume in downstream systems but loses semantic information about the original numeric type.
    - **Snapshot mode**: Specify the criteria for performing a snapshot when the connector starts:
        - `Initial`: The connector runs a snapshot of the database the first time it starts, or if an earlier snapshot didn't complete. After the snapshot completes, the connector begins to stream event records for subsequent database changes. When the connector restarts, it resumes streaming from where it stopped instead of running a new snapshot.
        - `InitialOnly`: The connector runs a snapshot of the database the first time it starts. After the snapshot completes, the connector stops and doesn't stream event records for subsequent database changes.
        - `NoData`: The connector doesn't run a snapshot. If the connector has a stored log sequence number (LSN), it resumes streaming changes from that position. Otherwise, it streams changes from the point when the PostgreSQL logical replication slot was created. Use this option only if all the data you need is still in the write-ahead log (WAL).
    - **Heartbeat interval (ms)**: Specifies the interval, in milliseconds, between heartbeat messages. Enter `0` to disable heartbeat messages, or leave it blank to use the connector default. Heartbeat messages let the connector report its latest processed position to the database, so the database can free WAL space that's no longer needed.
    - **Heartbeat action query**: Specifies a query that the connector runs on the source database when it sends a heartbeat message. Use this setting when the captured database has little traffic but shares a server with a busy database. For example, set it to a statement that inserts a row into a heartbeat table, such as `INSERT INTO heartbeat_table (text) VALUES ('heartbeat')`. These changes let the connector confirm its position, which prevents unbounded WAL growth. The heartbeat table must be included in the publication. If you use the `Filtered` publication mode, include the heartbeat table in **Table(s)**. The query runs only when heartbeat messages are sent. **Heartbeat interval (ms)** must be greater than `0`; if it's blank, heartbeat messages are disabled.
    - **Snapshot select statement override**: Specifies the table rows to include in a snapshot. Use this setting if you want a snapshot to include only a subset of the rows in a table. Select **Add**, and then enter the fully qualified table name in **Table** (for example, `public.my_table`) and a `SELECT` statement in **Select statement** (for example, `SELECT * FROM public.my_table WHERE id < 999`). This setting affects snapshots only. It doesn't apply to events that the connector reads from the log.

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

    :::image type="content" source="media/azure-sql-database-cdc-source-connector/enable-schema-handling.gif" alt-text="Screenshot showing the schema handling step with DeltaFlow and Raw CDC event options for a CDC source connector." lightbox="media/azure-sql-database-cdc-source-connector/enable-schema-handling.gif":::

1. Enable **event schema association**.
1. For **Workspace**, select a Fabric workspace for the schema set.
1. For **Schema set**, **+ Create** is selected by default, which creates a new schema set. You can change it to select an existing event schema set.
1. If you selected the **+ Create** option in the previous step, enter a name for the schema set.
1. On the **Review + connect** page, review the summary, and then select **Add** (Eventstream) or **Connect** (Real-Time hub).

    :::image type="content" source="media/postgresql-database-cdc-source-connector/review-create-page.png" alt-text="Screenshot that shows the Review and create page for the PostgreSQL database connector with extended features." lightbox="media/postgresql-database-cdc-source-connector/review-create-page.png":::

    For all tables or selected tables in the PostgreSQL database, the connector autodiscovers and creates schemas, and registers them with the schema registry.

### DeltaFlow: Analytics-ready event transformation (Preview)

When you enable **Analytics-ready events & auto-updated schema** (DeltaFlow), the connector provides the following capabilities:

- **Analytics-ready event shape**: Raw Debezium CDC events are transformed into a tabular format that mirrors the source table structure. Events are enriched with metadata columns including the change type (`insert`, `update`, or `delete`) and the event timestamp.
- **Automatic destination table management**: When you route DeltaFlow-enabled streams to a supported destination like an eventhouse, destination tables are automatically created to match the source table schema. You don't need to manually create or configure destination tables.
- **Schema evolution handling**: When source database tables change (for example, new columns are added or tables are created), DeltaFlow automatically detects the changes, updates the registered schemas, and adjusts the destination tables accordingly. This behavior minimizes manual intervention caused by schema changes.

> [!NOTE]
> DeltaFlow (Preview) is currently supported with Azure SQL Database CDC, Azure SQL Managed Instance CDC, SQL Server on virtual machine CDC, and PostgreSQL CDC source connectors.

For details on how DeltaFlow transforms raw CDC events into analytics-ready output, including operation types and metadata columns, see [DeltaFlow output transformation](../../delta-flow-output-transformation.md).
