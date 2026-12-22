---
title: Streaming vs Batching
description: Compare streaming and batch ingestion for an eventhouse in Microsoft Fabric. Choose based on data freshness, volume, and how many tables you ingest into.
#customer intent: As a data engineer, I want to compare streaming and batch ingestion so that I can choose an approach that fits my freshness, volume, and table-count needs.
ms.topic: concept-article
ms.subservice: rti-eventhouse
ms.date: 12/18/2026
---
# Streaming vs. batching ingestion

Latency is the obvious question, but it isn't the only one. Three questions drive the choice between streaming and batching ingestion in Fabric Eventhouse:

- How quickly do you need to query an event after it arrives?
- How much data arrives overall?
- How is that data spread across tables: a few busy tables, or thousands of tables that each get a trickle?

Both paths make data queryable. They optimize for different things.

## Two paths, two priorities

**Streaming ingestion optimizes for freshness.** It was designed for low latency, often subsecond, and for workloads spread across thousands of tables, each receiving a small trickle of events.

Data first lands in a row store, where it becomes queryable, and is later sealed into column-store storage. You don't need to wait for that transition to query it.

**Batching, also called queued ingestion, optimizes for throughput.** It groups incoming data into batches and writes it to column-store storage directly. This path is designed for large-scale ingestion: think petabytes per day, with appropriately sized infrastructure.

| | Streaming | Batching |
|---|---|---|
| Best fit | Fresh events, small frequent payloads, many low-volume tables | Sustained high volume, bulk loads |
| Initial storage | Row store, then column store | Column store |
| Main tradeoff | Lower throughput for a given Eventhouse capacity (CU) | More time before data is queryable |

Neither path makes latency or throughput independent of your workload.

## Many tables, a trickle for each

Some workloads ingest data into thousands, or even tens of thousands, of tables, with each table receiving only a few records per minute. Multitenant solutions that use a table for each customer or each device type often follow this pattern. The total volume can be high even though each table is quiet.

Batching doesn't handle this pattern well. The service builds batches for each table, so a quiet table rarely reaches the size or count threshold of its [batching policy](/kusto/management/batching-policy?view=microsoft-fabric). The time trigger seals the batch instead, which means:

- Every table waits for the full batching time before its data is queryable.
- Each sealed batch is tiny, so you get many small data shards (extents). The service then spends capacity merging them in the background.

Streaming is designed for this pattern. Small payloads land in the row store regardless of how many tables they target, become queryable right away, and are later sealed into column-store storage efficiently.

If your workload has many low-volume tables, choose streaming even when latency isn't a strict requirement.

## Same capacity, different ceilings

For a given cluster or Eventhouse capacity, expect streaming to reach its throughput ceiling before batching.

There isn't one universal GB/hour number. Schema, data format, ingestion mappings, and update policies all affect the work required to ingest each payload. Test with your actual data and transformations, not just a synthetic event count.

Streaming also has small per-request size limits. A 100 MB blob isn't a streaming payload: use queued ingestion for it. Consult the [streaming ingestion limits](/kusto/api/get-started/app-managed-streaming-ingest?view=microsoft-fabric#limitations) for your ingestion path rather than treating a compressed file's size as the only constraint.

## Automatic fallback can change your latency

Managed ingestion paths, such as Eventstream into Eventhouse, can use streaming or batching. Connectors, including OpenTelemetry integrations, also offer choices depending on their implementation and configuration.

Where managed streaming fallback is supported, requests that can't be served through streaming, because of throttling or transient failure, *fall back* to queued ingestion.

The visible symptom for this behavior is a jump from a few seconds of ingestion latency to tens of seconds, or longer depending on batching settings and load. That's a change of ingestion path, not necessarily stopped ingestion.

**Don't assume every connector or direct streaming API call provides automatic fallback.** Check the client or connection you're using.

## How to control it

Fabric Eventhouse defaults to streaming (Azure Data Explorer defaults to queued ingestion and you also need to enable it at cluster level). A connector or SDK can have its own default, so check both the destination and the ingestion client.

Use the [streaming ingestion policy](/kusto/management/streaming-ingestion-policy?view=microsoft-fabric&preserve-view=true) to enable or disable streaming at database or table level. A table-level setting takes precedence over the database setting.

The policy controls whether streaming is enabled; it doesn't turn a queued-only client into a streaming client. For queued ingestion, the [ingestion batching policy](/kusto/management/batching-policy?view=microsoft-fabric) controls when batches are sealed.

## Pick for the requirement, not the label

**Using Eventstream or Event Hubs doesn't automatically mean you're using streaming ingestion.** They describe how events reach your destination, not whether Eventhouse ingests them through streaming or batching. Check the ingestion client or connection configuration and the destination's streaming ingestion policy; don't infer the ingestion mode from the source's name.

- **Choose streaming** when fresh, queryable events are the priority, or when you ingest a trickle of data into many tables, and your workload fits its throughput and payload constraints.
- **Choose batching** when sustained volume matters more and some latency is acceptable.

We're investing in combining higher throughput with low latency. Today, size for the ingestion path your workload needs, and monitor both freshness and throughput.