---
title: Google Cloud Pub/Sub connector for Fabric event streams
description: The include file has the common content for configuring Google Cloud Pub/Sub connector for Fabric event streams and Real-Time hub.
ms.reviewer: xujiang2
ms.topic: include
ms.custom: sfi-image-nochange
ms.date: 12/07/2026
author: xujxu
ms.author: xujiang2
---

1. On the **Connect** screen, under **Connection**, select **New connection**.

    :::image type="content" source="media/google-cloud-pub-sub-source-connector/new-connection-link.png" alt-text="Screenshot that shows the Connect page for Google Cloud Pub/Sub." lightbox="media/google-cloud-pub-sub-source-connector/new-connection-link.png":::

1. On the **Connection settings** screen, fill out the required information.

   :::image type="content" source="media/google-cloud-pub-sub-source-connector/connect.png" alt-text="A screenshot of the Connection settings for the Google Cloud Pub/Sub source.":::

1. For **Project ID**, enter the Project ID from your Google Cloud Console.

   :::image type="content" source="media/google-cloud-pub-sub-source-connector/project.png" alt-text="A screenshot of the Project ID in the Google Cloud Console.":::

1. For **Subscription name**, open your Google Pub/Sub and select **Subscriptions**. You can find the Subscription ID in the list.

   :::image type="content" source="media/google-cloud-pub-sub-source-connector/subscription.png" alt-text="A screenshot of a computer Description automatically generated.":::

1. **Service account key** is a JSON file that contains the credentials of your service account. Follow the next steps to generate the file in Google Cloud.

   1. Select **IAM & Admin** in your Google Cloud Console.

      :::image type="content" source="media/google-cloud-pub-sub-source-connector/iam.png" alt-text="A screenshot of selecting IAM & Admin in Google Cloud Console.":::

   1. On the **IAM & Admin** page, under **Service Accounts**, select **CREATE SERVICE ACCOUNT**.

      :::image type="content" source="media/google-cloud-pub-sub-source-connector/create-account.png" alt-text="A screenshot of selecting Create service account.":::

   1. After configuring, give your role appropriate **Owner** permission, and then select **Done**.

      :::image type="content" source="media/google-cloud-pub-sub-source-connector/owner.png" alt-text="A screenshot of giving your role Owner permissions and then selecting Done.":::

   1. On the **Service accounts** page, select your role and then select **Manage keys** under **Actions**.

      :::image type="content" source="media/google-cloud-pub-sub-source-connector/actions.png" alt-text="A screenshot of selecting Manage keys under Actions.":::

   1. Under **ADD KEY**, select **Create new key**.

      :::image type="content" source="media/google-cloud-pub-sub-source-connector/add-key.png" alt-text="A screenshot of selecting Create new key.":::

   1. Download the JSON file, copy the JSON content, and enter it as **Service account key** on the Fabric **Connection settings** screen.

      >[!IMPORTANT]
      >This JSON file can be downloaded only once.

1. Select **Connect** on the **Connection settings** screen.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


