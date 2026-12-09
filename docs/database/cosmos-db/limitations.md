---
title: Cosmos DB Database Limitations
description: Learn about the current limitations and restrictions when using Cosmos DB databases in Microsoft Fabric phase.
ms.reviewer: mjbrown
ms.topic: concept-article
ms.date: 12/08/2026
ms.search.form: Databases Limitations
ms.custom: references_regions
ai-usage: ai-assisted
---

# Limitations in Cosmos DB in Microsoft Fabric

This article lists current limitations for Cosmos DB in Microsoft Fabric.

**The content in this article changes regularly. For the latest limitations, revisit this article periodically.**

## Quotas and limits

- Databases support a maximum of 25 containers.
- Containers support a maximum autoscale throughput of **50,000** request units per second (RU/s).
- Containers created in the Fabric portal are automatically allocated **5,000** RU/s maximum autoscale throughput.
- Containers created using a software development kit (SDK) can be set with a minimum of **1,000** RU/s up to the maximum allowed autoscale throughput.
- Containers created through an SDK must have throughput set to autoscale during container creation or an error will be thrown.
  
    > [!TIP]
    > Maximum throughput more than 50,000 RU/s can be increased with a support ticket.
    > Maximum containers more than 25 can be increased with a support ticket.

## Customer managed keys

- Customer managed key (CMK) encryption is not currently available in Cosmos DB in Microsoft Fabric.

## Artifact renaming

- Artifact renaming is not currently supported.

## Private Link support

- Private Link isn't supported at the Cosmos DB item level. Fabric supports [workspace-level private links](../../security/security-workspace-level-private-links-overview.md) and [tenant-level private links](../../security/security-private-links-overview.md).

## Authorization

- You can set Fabric [item permissions](../../security/permission-model.md#item-permissions) on an individual Cosmos DB item. Item permissions on the mirrored item grant read access only. Anything beyond read requires a workspace role.

## Localization and accessibility

- Cosmos Data Explorer in Microsoft Fabric is currently only available in `en-us` and currently lacks the accessibility features of the Fabric portal.

## Regional availability

- Microsoft Fabric is available in specific Azure regions. For the complete list of regions where Fabric capacity is available, see [Fabric regional availability](../../admin/region-availability.md).

  Cosmos DB in Fabric is currently not supported in the following regions:
  - India West
  - Qatar Central
  - UAE Central
  - Austria East
  - Chile Central
  - South Central US

## Data

- Documents within Cosmos DB have a 2 MB limit. String values up to 2 MB can be queried from the SQL analytics endpoint.

## Vector and full-text indexing and search

- For limitations on vector indexing and search see, [Cosmos DB vector limitations](/azure/cosmos-db/nosql/vector-search#current-limitations)
- For limitations on full-text indexing and search see, [Cosmos DB full-text limitations](/azure/cosmos-db/gen-ai/full-text-search-faq#limitations)

## Programmability

- Cosmos DB stored procedures, triggers, and user-defined functions aren't supported.

## Fabric limitations for Azure workloads

### Support for `run-as` using workspace identity

Currently Microsoft Fabric does not support `run-as` functionality with Workspace Identity. Operations execute with the identity of the user that created them, not the user executing them. For example, when any user runs a notebook within a workspace, it will always execute in the context of the user who originally created that notebook.

## Related content

- [Learn about Cosmos DB in Microsoft Fabric](overview.md)
- [Frequently asked questions about Cosmos DB in Microsoft Fabric](faq.yml)

