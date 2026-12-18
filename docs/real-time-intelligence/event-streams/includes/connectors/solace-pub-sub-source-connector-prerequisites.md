---
title: Description and prerequisites for Solace PubSub+ source
description: The include file provides description, a note, and prerequisites for using a Solace PubSub+ source in an eventstream or in Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/18/2026
author: xujxu
ms.author: xujiang2
---


Solace PubSub+ is a fully managed enterprise message broker that provides message queues and publish-subscribe topics. Microsoft Fabric event streams allow you to connect to Solace PubSub+, enabling messages from Solace PubSub+ to be ingested into Fabric eventstream and routed to various destinations within Fabric. 

## Prerequisites  
Before you start, you must complete the following prerequisites: 

- Access to a workspace in the Fabric capacity license mode or the Trial license mode with Contributor or higher permissions.
- Appropriate permissions on the Solace PubSub+ event broker services. 
- Ensure that the Solace Message Format service is enabled to support TCP-based messaging. 
- Confirm that the event broker is publicly accessible and not behind a firewall or secured in a virtual network. If it resides in a protected network, connect to it by using [Eventstream connector virtual network injection](../../streaming-connector-private-network-support-guide.md).
