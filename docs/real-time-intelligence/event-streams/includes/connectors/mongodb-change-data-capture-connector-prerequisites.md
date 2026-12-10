---
title: MongoDB CDC connector - prerequisites
description: This file has the prerequisites for configuring a Mongo Change Data Capture (CDC) connector for Fabric event streams and Real-Time hub.
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/10/2026
author: xujxu
ms.author: xujiang2
---

The MongoDB CDC Connector for Eventstream allows you to stream Change Data Capture (CDC) events from MongoDB into Fabric Eventstream. It supports MongoDB Atlas and self-managed MongoDB deployments. By using this connector, you can capture real-time database changes and stream them directly into Eventstream for immediate processing and analytics.

## Prerequisites

- A workspace in Fabric capacity or Trial license mode, with **Contributor** or higher permissions.  
- A MongoDB replica set or sharded cluster running MongoDB 6.0 or later. Change streams aren't available on standalone servers.
- Your MongoDB cluster should be publicly accessible and not be behind a firewall or secured in a virtual network. If it resides in a protected network, connect to it by using [Eventstream connector vNet injection](../../streaming-connector-private-network-support-guide.md).
- Change stream pre- and post-images enabled on each collection that you want to capture.  
- An eventstream in Fabric. If you don’t have one, [create an eventstream](../../create-manage-an-eventstream.md).  

## Set up a MongoDB instance

This example uses **MongoDB Atlas**, the managed MongoDB service on MongoDB Cloud. 

Enable change stream pre- and post-images on each target collection. Run the following command in the MongoDB shell:

```javascript
db.runCommand({
  collMod: "<collectionName>",
  changeStreamPreAndPostImages: { enabled: true }
});
```
> [!NOTE]
> You need a user with the `atlasAdmin` role, which includes the `collMod` action, to run this command. If you don’t have these permissions, ask a colleague with the `atlasAdmin` role to enable change stream pre- and post-images on the target collections before capturing changes in your eventstream.

You must also create or use an existing MongoDB user with the `read` role (or higher) on the target database. In MongoDB Atlas on MongoDB Cloud, go to **Database Access** to verify the user’s role.

:::image type="content" source="./media/mongodb-change-data-capture-connector/database-access.png" alt-text="Screenshot that shows how to edit role for MongoDB database." lightbox="./media/mongodb-change-data-capture-connector/database-access.png":::
