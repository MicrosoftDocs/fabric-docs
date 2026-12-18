---
title: Azure Data Explorer connector for Fabric eventstreams
description: This file has the common content for configuring an Azure Data Explorer connector for Fabric eventstreams and real-time hub. 
ms.topic: include
ms.date: 12/10/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

1. On the **Configure connection settings** page, select **New connection**.

    :::image type="content" source="./media/azure-data-explorer-connector/new-connection-button.png" alt-text="Screenshot that shows the page for configuration connection settings.":::
1. In the **Connection settings** section of the popup window, follow these steps:
    1. For **Cluster**, enter the URI of your Azure Data Explorer cluster.
    1. Leave the **Database** and **Table name or Azure Data Explorer query** boxes empty. The connector ignores any values that you enter here. You specify the database and tables on the **Configure connection settings** page in the next step.

       > [!NOTE]
       > The Eventstream Azure Data Explorer connector doesn't currently support custom queries. Any Azure Data Explorer query that you enter is ignored.

    1. For **Connection name**, enter a name for the connection to the Azure Data Explorer cluster.  
    1. For **Authentication kind**, only **Organizational account** is currently supported.
    1. Select **Connect**.

    :::image type="content" source="./media/azure-data-explorer-connector/connection-settings-credentials.png" alt-text="Screenshot that shows connection settings and credentials.":::
1. On the **Configure connection settings** page, follow these steps:
    1. In the **Database** box, enter the name of your database.
    1. In the **Enter table name(s)** box, enter one or more table names. Separate multiple table names with commas, for example `table1, table2`.

        :::image type="content" source="./media/azure-data-explorer-connector/connection-settings-done.png" alt-text="Screenshot that shows completed connection settings.":::

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).
