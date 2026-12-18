---
title: Amazon Kinesis Data Streams connector for Fabric event streams
description: This file has the common content for configuring an Amazon Kinesis Data Streams connector for Fabric event streams and Real-Time hub.
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/18/2026
author: xujxu
ms.author: xujiang2
---


1. On **Configure connection settings**, select **New connection**. If you already have a connection to your Kinesis data stream, select it from the **Connection** dropdown list, and then go to step 5.

    :::image type="content" source="./media/amazon-kinesis-data-streams-connector-configuration/new-connection-link.png" alt-text="Screenshot that shows the Connect page with the New connection highlighted.":::
1. In **Connection settings**, for **Kinesis data stream name**, enter the name of your Amazon Kinesis data stream.

    :::image type="content" border="true" source="media/amazon-kinesis-data-streams-connector-configuration/data-stream-name.png" alt-text="A screenshot of the Amazon Kinesis data stream screen.":::
1. In **Connection credentials**, complete the following steps:
    1. Enter a name for this cloud connection in **Connection name**.
    1. For **Data gateway**, select the appropriate option based on your network configuration:
        - If you connect to Amazon Kinesis over the public internet, select **(none)**.
        - If you want to connect through a streaming virtual network data gateway, select the streaming virtual network data gateway (prefixed with **[Streaming VNet]**). Select the refresh icon to get the newly created gateway listed.

        > [!NOTE]
        > If you select a data gateway, skip the test connection step in this connection creation wizard.
    1. Confirm that **Access Key** is selected for **Authentication kind**.
    1. For **Access key ID** and **Secret access key**, enter an access key for an AWS Identity and Access Management (IAM) user that can read from your Kinesis data stream. AWS shows the secret access key only when you create the key, so use the secret you saved then. If you don't have it, create a new access key in the IAM console: select **Security credentials**, and then go to **Access keys**. For more information, see [Manage access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).

    :::image type="content" source="./media/amazon-kinesis-data-streams-connector-configuration/credentials.png" alt-text="A screenshot of how to access the Amazon Web Services (AWS) Kinesis security credentials.":::
1. Select **Connect**. 

    :::image type="content" source="./media/amazon-kinesis-data-streams-connector-configuration/connect.png" alt-text="A screenshot of the Connect screen.":::

1. On **Configure connection settings**, under **Configure Amazon Kinesis Data Streams data source**, for **AWS region**, select the region of your data stream, for example `us-west-2 (US West Oregon)`. You can find the region code, such as **us-west-2**, in the Kinesis **Data stream summary**.

    :::image type="content" source="./media/amazon-kinesis-data-streams-connector-configuration/source-name-region.png" alt-text="A screenshot of the Region field for Configure Amazon Kinesis data source.":::
1. Optionally, expand **Advanced settings**, and for **Starting position**, select where to start reading records from the stream:
    - `TRIM_HORIZON`: Start reading from the oldest record in the shard.
    - `LATEST`: Start reading just after the most recent record in the shard.
    - `AT_TIMESTAMP`: Start reading from the record at the time stamp that you specify. For **Starting timestamp**, enter the time in ISO 8601 format, for example `2026-12-18T08:00:00.000Z`.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


