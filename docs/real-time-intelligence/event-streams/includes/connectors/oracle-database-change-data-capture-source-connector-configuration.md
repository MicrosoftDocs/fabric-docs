---
title: Oracle Database CDC connector for Fabric event streams
description: This include file has the common content for configuring an Oracle Database Change Data Capture (CDC) connector for Fabric event streams and Real-Time hub.
ms.reviewer: xujiang2
ms.topic: include
ms.custom: sfi-image-nochange
ms.date: 12/17/2026
author: xujxu
ms.author: xujiang2
---

1. Under **Connection**, select an existing connection, or select **New connection** and enter the following information in the **Connection settings** dialog:

   - **Server**: Your Oracle endpoint in the format `<host>:<port>/<SID>`, for example `your-oracle-host.example.com:1521/ORCLCDB`. For a container database (CDB) installation, enter the SID of the CDB, and then enter the pluggable database (PDB) name in **Advanced settings**.
   - **Connection name**: A name for this connection.
   - **Authentication kind**: Select **Basic**.
   - **Username**: The Oracle database user with CDC permissions.
   - **Password**: The password for the database user.

1. Select **Connect**.

   :::image type="content" source="./media/oracle-cdc-configuration/connect.png" alt-text="Screenshot that shows the Connection settings dialog for a new Oracle DB (CDC) connection." lightbox="./media/oracle-cdc-configuration/connect.png":::

1. After the connection is established, choose the tables to capture by selecting **All tables** or **Enter table name(s)**. If you choose **Enter table name(s)**, enter a comma-separated list of full table identifiers (`schemaName.tableName`) for the Oracle database tables to monitor.

1. You can expand **Advanced settings** to access more configuration options for the Oracle Database CDC source:
   - **Snapshot locking mode**: Controls whether and for how long the connector holds a table lock. Table locks prevent certain types of table operations from occurring while the connector performs a snapshot.
      - `Shared` (default): Enables concurrent access to the table, but prevents any session from acquiring an exclusive table lock. The connector acquires a ROW SHARE level lock while it captures table schema.
      - `None`: Prevents the connector from acquiring any table locks during the snapshot. Use this setting only if no schema changes might occur during snapshot creation.
   - **Decimal handling mode**: Specifies how the connector should handle floating-point values for `NUMBER`, `DECIMAL`, and `NUMERIC` columns. You can set one of the following options:
      - `Precise` (default): Represents values precisely by using `java.math.BigDecimal` values represented in change events in binary form.
      - `Double`: Represents values by using double values. Using double values is easier, but can result in a loss of precision.
      - `String`: Encodes values as formatted strings. Using the `String` option is easier to consume, but results in a loss of semantic information about the real type.
   - **Snapshot mode**: Specifies the mode that the connector uses to take snapshots of a captured table.
      - `Initial` (default): The snapshot includes the structure and data of the captured tables. Specify this value to populate topics with a complete representation of the data from the captured tables. If the snapshot completes successfully, the connector doesn't run the snapshot again at the next start.
      - `InitialOnly`: The snapshot includes the structure and data of the captured tables. The connector performs an initial snapshot and then stops, without processing any subsequent changes.
      - `NoData`: The snapshot includes only the structure of captured tables. Specify this value if you want the connector to capture data only for changes that occur after the snapshot.
   - **Store schema history only for captured tables**: When set to `True`, the schema history stores data definition language (DDL) statements only for the tables that you select for capture, which reduces memory use. If you add tables to capture later, you might need a new snapshot because earlier schema changes for those tables weren't recorded.
   - **Pluggable database (PDB) name**: The name of the Oracle pluggable database (PDB) to capture changes from. Use this setting only for Oracle container database (CDB) installations. The **Server** value of the connection must still identify the CDB.
   - **Snapshot select statement override**: Specifies the table rows to include in a snapshot. Use this setting if you want a snapshot to include only a subset of the rows in a table. Select **Add**, and then enter the fully qualified table name in **Table** (for example, `INVENTORY.ORDERS`) and a `SELECT` statement in **Select statement** (for example, `SELECT * FROM INVENTORY.ORDERS WHERE ORDER_ID < 999`). This setting affects snapshots only. It doesn't apply to events that the connector reads from the log.

1. Select **Next** to continue.

   :::image type="content" source="./media/oracle-cdc-configuration/next.png" alt-text="Screenshot that shows the Oracle DB (CDC) source configuration with Advanced settings expanded." lightbox="./media/oracle-cdc-configuration/next.png":::

1. On **Review + connect**, review your settings.

1. Select **Add** (Eventstream) or **Connect** (Real-Time hub). 

   :::image type="content" source="./media/oracle-cdc-configuration/add.png" alt-text="Screenshot that shows the Review + connect page for the Oracle DB (CDC) source." lightbox="./media/oracle-cdc-configuration/add.png":::


