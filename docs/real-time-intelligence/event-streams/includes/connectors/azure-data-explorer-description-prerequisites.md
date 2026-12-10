---
title: Description and prerequisites for Azure Data Explorer connector
description: The include file provides description, a note, and prerequisites for using an Azure Data Explorer connector.
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/10/2026
author: xujxu
ms.author: xujiang2
---


Azure Data Explorer is a fully managed, high-performance platform that delivers real-time insights from massive streaming data. Use Microsoft Fabric eventstreams to connect to an Azure Data Explorer database, stream new rows from its tables, and route them to destinations in Fabric.

## Prerequisites

- Access to a workspace with the **Fabric** capacity or **Fabric Trial** workspace type with Contributor or higher permissions.
- An active Azure subscription.
- An Azure Data Explorer cluster with at least one database deployed. Ensure that the cluster is publicly accessible and not restricted by a firewall or a virtual network. If it resides in a protected network, connect to it by using [Eventstream connector virtual network injection](../../streaming-connector-private-network-support-guide.md).
- At least the **Database Viewer** role on the Azure Data Explorer database. For more information, see [Role-based access control](/kusto/access-control/role-based-access-control?view=azure-data-explorer&preserve-view=true).
- The [IngestionTime policy](/kusto/management/ingestion-time-policy?view=azure-data-explorer&preserve-view=true) enabled on each source table. The connector uses [database cursors](/kusto/query/database-cursor?view=azure-data-explorer&preserve-view=true) to read new rows, and database cursors work only on tables that have this policy enabled.


