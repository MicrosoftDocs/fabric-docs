---
title: Azure Blob Storage connector for Fabric event streams
description: The include file has the common content for configuring Azure Blob Storage connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/20/2026
author: xujxu
ms.author: xujiang2
---

1. On the **Connect** screen, do these steps:
    1. **Event source type** shows `Azure Blob Storage`. You can't change it.
    1. Select the **Subscription** that has the storage account.
    1. Select the **Azure Blob Storage account** that you want to capture in the eventstream. The list shows only **StorageV2 (general purpose v2)**, **BlockBlobStorage**, and **BlobStorage** accounts. An account that this eventstream already links to Fabric events is unavailable.

       Fabric uses an Azure Event Grid system topic to receive events from the storage account:

       - If the storage account already has a system topic, the screen shows **The Azure Blob Storage system events are available for this account.** Fabric uses the existing system topic. Select **View in Azure portal** to open the storage account in the Azure portal.
       - If the storage account doesn't have a system topic, Fabric creates one named `<storage-account-name>-system-topic` in the storage account's resource group. If you don't have permission to create it, the screen shows an error. Ask an Azure administrator to grant you the **EventGrid Contributor** role on the resource group, or select a different account.

   :::image type="content" border="true" source="media/azure-blob-storage-source-connector/connect.png" alt-text="A screenshot of the Connect screen.":::

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


    

