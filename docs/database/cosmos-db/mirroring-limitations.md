---
title: Mirroring Limitations in Cosmos DB
description: Learn how data is mirrored from Cosmos DB in Microsoft Fabric to OneLake. Discover limitations and benefits.
ms.topic: limits-and-quotas
ms.date: 12/08/2026
ai-usage: ai-assisted
---

# Mirroring limitations in Cosmos DB database in Microsoft Fabric

This article details the current limitations for mirroring for Cosmos DB databases in Microsoft Fabric. The limitation and quota details on this page are subject to change in the future.

## Availability limitations

- Mirroring to OneLake is available wherever Cosmos DB in Fabric is available. For exceptions, see [Limitations in Cosmos DB in Fabric](limitations.md#regional-availability).

## Security limitations

- Fabric workspace permissions automatically grant access to mirrored Cosmos DB data. Users with workspace access inherit corresponding permissions to query and view mirrored data.

- You can set [item permissions](../../security/permission-model.md#item-permissions) on the mirrored item, but they grant read access only. Anything beyond read requires a workspace role.

[!INCLUDE[Cosmos DB Mirroring Limitations](../../mirroring/cosmos-db/includes/mirroring-limitations.md)]

<a id="data-warehouse-limitations"></a>

## SQL analytics endpoint limitations

- The SQL analytics endpoint supports **varchar(max)** values up to 2 MB, the maximum Cosmos DB document size.

## Mirrored item limitations

- Mirroring to OneLake is always on and can't be stopped or restarted.

## Related content

- [Learn about Cosmos DB in Microsoft Fabric](overview.md)
- [Frequently asked questions about Cosmos DB in Microsoft Fabric](faq.yml)
- [Review limitations of Cosmos DB in Microsoft Fabric](limitations.md)
