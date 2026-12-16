---
title: Description and prerequisites for Confluent Cloud source
description: The include file provides description and prerequisites for using a Confluent Cloud for Apache Kafka source in an eventstream or in Real-Time hub. 
ms.reviewer: zhenxilin
ms.topic: include
ms.date: 12/04/2026
author: xujxu
ms.author: xujiang2
---

Confluent Cloud for Apache Kafka is a streaming platform offering powerful data streaming and processing functionalities using Apache Kafka. By integrating Confluent Cloud for Apache Kafka as a source within your eventstream, you can seamlessly process real-time data streams before routing them to multiple destinations within Fabric. 

## Prerequisites 

- Access with Contributor or higher permissions to a workspace in either Fabric capacity license mode or Trial license mode.
- A Confluent Cloud for Apache Kafka cluster and an API Key. 
- Your Confluent Cloud for Apache Kafka cluster should be publicly accessible and not be behind a firewall or secured in a virtual network. If it resides in a protected network, connect to it by using [Eventstream connector virtual network injection](../../streaming-connector-private-network-support-guide.md). 
- If you plan to use **TLS/mTLS settings**, make sure the required certificates are available in an **Azure Key Vault**:

    - Import the required certificates into Azure Key Vault in **.pem** format. You can store the CA certificate as a Key Vault certificate or as a Key Vault secret.
    - The user who configures the source and previews data must have permission to access the certificates in the Key Vault (for example, **Key Vault Certificate User** or **Key Vault Administrator**). If you store the CA certificate as a secret, the user needs permission to list and read secrets (for example, **Key Vault Secrets User**).  
    - If the current user doesn’t have the required permissions, data can’t be previewed from this source in Eventstream.
