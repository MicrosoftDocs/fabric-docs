---
title: Google Cloud Pub/Sub connector for Fabric event streams
description: The include file has the common content for configuring Google Cloud Pub/Sub connector for Fabric event streams and Real-Time hub.
ms.reviewer: xujiang2
ms.topic: include
ms.custom: sfi-image-nochange
ms.date: 12/18/2026
author: xujxu
ms.author: xujiang2
---

1. On **Configure connection settings**, select **New connection**. If you already have a connection to your Google Cloud Pub/Sub subscription, select it from the **Connection** dropdown list, and then go to [Stream or source details](#stream-or-source-details).

    :::image type="content" source="media/google-cloud-pub-sub-source-connector/new-connection-link.png" alt-text="Screenshot that shows the Connect page for Google Cloud Pub/Sub." lightbox="media/google-cloud-pub-sub-source-connector/new-connection-link.png":::

1. In the **Connection settings** dialog, complete the following steps.

    :::image type="content" source="media/google-cloud-pub-sub-source-connector/connect.png" alt-text="A screenshot of the Connection settings for the Google Cloud Pub/Sub source.":::

    1. For **Project ID**, enter the project ID from your Google Cloud console.

        :::image type="content" source="media/google-cloud-pub-sub-source-connector/project.png" alt-text="A screenshot of the Project ID in the Google Cloud Console.":::

    1. Enter a name for this cloud connection in **Connection name**.
    1. For **Data gateway**, select the appropriate option based on your network configuration:
        - If you connect to Google Cloud Pub/Sub over the public internet, select **(none)**.
        - If you want to connect through a streaming virtual network data gateway, select the streaming virtual network data gateway (prefixed with **[Streaming VNet]**). Select the refresh icon to get the newly created gateway listed.

        > [!NOTE]
        > If you select a data gateway, skip the test connection step in this connection creation wizard.
    1. Confirm that **Subscription** is selected for **Authentication kind**.
    1. For **Subscription ID**, enter the ID of the Pub/Sub subscription that the eventstream reads from. To find it, open Pub/Sub in your Google Cloud console and select **Subscriptions**. The subscription ID is shown in the list.

        :::image type="content" source="media/google-cloud-pub-sub-source-connector/subscription.png" alt-text="A screenshot of the Subscriptions list in Google Cloud Pub/Sub.":::

    1. For **Service account key**, enter the content of the JSON key file of your Google Cloud service account. To generate the key file in Google Cloud, follow these steps:

        1. Select **IAM & Admin** in your Google Cloud console.

            :::image type="content" source="media/google-cloud-pub-sub-source-connector/iam.png" alt-text="A screenshot of selecting IAM & Admin in Google Cloud Console.":::

        1. On **IAM & Admin**, under **Service Accounts**, select **CREATE SERVICE ACCOUNT**.

            :::image type="content" source="media/google-cloud-pub-sub-source-connector/create-account.png" alt-text="A screenshot of selecting Create service account.":::

        1. After you configure the service account, grant it the **Owner** role, and then select **Done**.

            :::image type="content" source="media/google-cloud-pub-sub-source-connector/owner.png" alt-text="A screenshot of giving your role Owner permissions and then selecting Done.":::

        1. On **Service accounts**, select your service account, and then select **Manage keys** under **Actions**.

            :::image type="content" source="media/google-cloud-pub-sub-source-connector/actions.png" alt-text="A screenshot of selecting Manage keys under Actions.":::

        1. Under **ADD KEY**, select **Create new key**.

            :::image type="content" source="media/google-cloud-pub-sub-source-connector/add-key.png" alt-text="A screenshot of selecting Create new key.":::

        1. Download the JSON file, copy the JSON content, and enter it in **Service account key** in the **Connection settings** dialog.

            > [!IMPORTANT]
            > You can download this JSON file only once.

1. Select **Connect** in the **Connection settings** dialog.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


