---
title: Add a data source to Data Agent
description: Get started with Data Agent by adding your Fabric data sources, and learn about how data agents allow you to curate an expert over your data. 
ms.reviewer: shradha
reviewer: shradha
ms.topic: how-to
ms.date: 12/11/2026
ms.search.form: Data Agent
ai-usage: ai-assisted
---

# Add and configure data sources in Fabric data agent

Data Agent in Microsoft Fabric enables organizations to build conversational experiences over their enterprise data. By connecting Fabric artifacts to a Data Agent, users can translate natural language questions into precise queries, empowering stakeholders, from analysts to executives, to unlock insights without writing a single line of code. This article walks through every data source that Data Agent supports today and the configuration capabilities available for each data source.

## Overview

Data Agent supports the following data source categories:

| Category | Artifacts | Query Language | Key Scenario |
|---|---|---|---|
| **SQL** | Lakehouse, Data Warehouse, SQL Database, Mirrored Databases | T-SQL | Structured analytics over relational and Delta Lake data |
| **Eventhouse** | Eventhouse KQL Database | KQL | Real-time intelligence and time-series analytics |
| **Semantic Model** | Power BI Semantic Models | DAX | Business logic, calculated measures, and curated metrics |
| **Graph (preview)** | Graph Model | GQL | Relationship-rich data exploration and graph analytics |
| **Ontology (preview)** | Fabric Ontology and its associated underlying sources | T-SQL, KQL, or DAX | Governed domain context and source-native queries |
| **Azure AI Search (preview)** | Azure AI Search Index | Natural language + search | Unstructured data retrieval (PDFs, text, enriched content) |

> [!TIP]
> A single Data Agent can use up to five data sources in any combination.

# [SQL](#tab/sql)
### Supported items

- **Lakehouse**—Delta Lake tables surfaced through the SQL analytics endpoint.
- **Data Warehouse**—Full Fabric warehouse with T-SQL surface area.
- **SQL database in Fabric**—Fabric-native SQL databases.
- **Mirrored Databases**—External databases mirrored into Fabric (for example, Azure SQL, Cosmos DB, Snowflake).

Every SQL source in Fabric comes with a **SQL analytics endpoint**, a high-performance, read-only T-SQL query surface over OneLake Delta data. Data Agent uses a built-in **NL2SQL** service that:

1. Translates your natural language question into a T-SQL query by using the schema you select, instructions, and example queries.
1. Validates the generated query against the schema selection to ensure it only references approved tables and views.
1. Executes the query through the SQL analytics endpoint and returns human-readable results.


# [Eventhouse](#tab/kql)
### Supported items

- **Eventhouse KQL Database**—Fabric's Real-Time Intelligence store for streaming, event-driven, and time-series data.

Data Agent connects to the **Eventhouse KQL Database Endpoint** and uses Kusto's built-in **NL2KQL** to enable the following capabilities:

1. Your question is translated into a KQL query by using the selected schema and any provided instructions or examples.
1. The query is validated to confirm it only touches the approved schema entities.
1. On approval, the query runs against the Kusto engine, which is optimized for low-latency, high-throughput analytical workloads.

# [Semantic model](#tab/dax)

### Supported items

- **Power BI Semantic Models**—Published datasets containing tables, relationships, measures, calculated columns, and hierarchies.

Every semantic model in Fabric exposes an **XMLA Endpoint**, which Data Agent uses to execute DAX queries. The built-in **NL2DAX** service:

1. Translates natural language into a DAX query, leveraging the model's metadata (table descriptions, column synonyms, measure definitions, relationships).
1. Validates the query against the selected schema.
1. Executes via the XMLA Endpoint and returns formatted results.

# [GQL (preview)](#tab/gql)

### Supported items

- **Graph Model**—Fabric graph artifacts that define node and edge schemas.

Graph Data Agent can run **GQL queries** and surface insights from your graph data sources in Fabric. To configure such an agent, add a graph model or graph queryset as your data source.

When the data agent runs GQL against a graph data source, the underlying Fabric graph item runs the query and incurs [graph operation](../graph/overview.md#pricing-and-capacity-units) consumption.

# [Ontology (preview)](#tab/Ontology)
### Supported items

- **Fabric Ontology**—A semantic layer that captures domain knowledge, entity definitions, and relationships.

After you configure an Ontology in Fabric, add it to a data agent as a context source. The data agent uses its entity definitions, properties, relationships, synonyms, mappings, and bindings to interpret a question and identify a relevant underlying data source. It then generates a source-native SQL, KQL, or DAX query, runs the query against that source, and presents the result.

Ontology provides semantic meaning but isn't the query execution endpoint. The underlying source executes the generated query by using the requesting user's permissions. For setup, configuration, permissions, and limitations, see [Use Ontology as context in Fabric data agent](data-agent-ontology-sources.md).

# [Unstructured data (preview)](#tab/unstructured-data)
### Supported items

- **Azure AI Search Index**—Indexes built in Azure AI Foundry over unstructured content such as PDFs, text files, and other enriched documents.

Data Agent connects directly to your Azure AI Search index using a resource URL. When a user asks a question, the agent sends the query (with the user's identity for access control) to the search index, retrieves the most relevant document chunks, and composes a final answer. Citations are included automatically when the index contains URL or file path fields.


---

## Configure your data source

# [SQL](#tab/sql)
### Supported configurations for SQL sources
| Configuration | Supported | Details |
|---|---|---|
| Schema selection | ✅ Yes | Select specific **Tables**, **Views**, and **Functions** to scope the agent. |
| Agent instructions | ✅ Yes | Guide the agent on when and how to route questions to this source. |
| Data source instructions | ✅ Yes | Provide table descriptions, join logic, key column details, and business terminology to NL2SQL. |
| Data source description | ✅ Yes | Description that helps the agent determine whether this data source is relevant to the user's question. |
| [Schema object descriptions](data-agent-schema-object-descriptions.md) | ✅ Yes | Provide business context for tables, columns, and other schema elements to improve SQL query generation. |
| [Topics](data-agent-topics.md) | ✅ Yes | Provide up to 1 million characters of topic-based instructions. The data agent retrieves relevant sections for NL2SQL. |
| Example queries | ✅ Yes | Supply natural-language/SQL pairs so the agent can learn complex query patterns. Top examples are automatically retrieved via vector similarity. |

# [Eventhouse](#tab/kql)
### Eventhouse KQL sources supported configurations
| Configuration | Supported | Details |
|---|---|---|
| Schema selection | ✅ Yes | Select specific **Tables**, **Materialized Views**, **Functions**, and **Shortcuts** to scope the agent. |
| Agent instructions | ✅ Yes | Guide the agent on when and how to route questions to this source. |
| Data source instructions | ✅ Yes | Provide context about tables, MVs, Functions, and Shortcuts to NL2KQL. |
| Data source description | ✅ Yes | Description that helps the agent determine whether this data source is relevant to the user's question. |
| Topics | ❌ No | Topics are supported only for SQL data sources that use NL2SQL. |
| Example queries | ✅ Yes | Supply natural-language/KQL pairs to teach the agent complex aggregation and join patterns. |


# [Semantic model](#tab/dax)
### Semantic model supported configurations
| Configuration | Supported | Details |
|---|---|---|
| Schema selection | ✅ Yes | Select tables to expose. In the source-configuration preview, select tables and columns directly in the data agent. Before import, use the model's **Prep data for AI** schema for column-level control. |
| Agent instructions | ✅ Yes | Guide the agent on when to choose the semantic model to answer questions. |
| Data source instructions | ✅ Yes (preview) | Add model-specific DAX guidance directly in the data agent. Before import, the agent uses AI instructions from **Prep data for AI** instead. |
| Data source description | ✅ Yes (preview) | Describe the model's contents and when the agent should select it. |
| Topics | ❌ No | Topics are supported only for SQL data sources that use NL2SQL. |
| Example queries | ✅ Yes (preview) | Add static DAX queries or parameterized query templates. A matching question runs the authored DAX directly, with parameter substitution for templates. |

To configure a source in the data agent, the model must have no **Prep data for AI** settings, or you must import its supported settings first. Until import, the agent continues using the model's AI data schema, AI instructions, and verified answers. After import, it uses only the source configurations in the data agent; verified answers aren't imported or used by this agent. For permissions, limitations, and setup, see [Configure semantic model sources](data-agent-semantic-model-sources.md).

# [GQL (preview)](#tab/gql)
### Graph model supported configurations

| Configuration | Supported | Details |
|---|---|---|
| Schema selection | ❌ No | Graph doesn't let you scope your agent to specific nodes and edges. |
| Agent instructions | ✅ Yes | Guide the agent on when and how to route questions to this source. |
| Data source instructions | ✅ Yes | Passed to the NL2GQL engine to guide query generation. |
| Data source description | ✅ Yes | Description that helps the agent determine whether this data source is relevant to the user's question. |
| Topics | ❌ No | Topics are supported only for SQL data sources that use NL2SQL. |
| Example queries | ✅ Yes | Passed to NL2GQL to teach complex graph traversal patterns. |

# [Ontology (preview)](#tab/Ontology)
### Ontology supported configurations

| Configuration | Supported | Details |
|---|---|---|
| Schema selection | ❌ No | Entity selection within an Ontology isn't supported. |
| Agent instructions | ✅ Yes | Guide the agent on when and how to use the Ontology context. |
| Data source instructions | ✅ Yes* | Mount an eligible underlying source to provide source-specific query guidance. |
| Data source description | ✅ Yes* | Mount an eligible underlying source to describe its contents and the questions it can answer. |
| Topics | ❌ No | Topics aren't supported for Ontology-bound data sources. |
| Example queries | ✅ Yes* | Mount an eligible underlying source to provide natural-language and source-native query pairs. |

*\*These configurations apply only to the mounted underlying source in the data agent. They aren't written back to the Ontology, and availability depends on the underlying source type. For details, see [Use Ontology as context in Fabric data agent](data-agent-ontology-sources.md#supported-configurations-for-underlying-sources).*

# [Unstructured data (preview)](#tab/unstructured-data)
### Unstructured data configurations
| Setting | Details |
|---|---|
| Display Name | Custom name shown for the index in the agent experience. |
| Search Type | Choose from full-text, hybrid, or semantic search depending on your index configuration. |
| Number of Documents | Control how many documents are retrieved per query (recommended: 3–20). |
| Context / Description | Describe the index contents, key fields, and usage guidance to help routing. |
| Agent Instructions | Guide how the agent interprets search results and composes the final answer. |
| Topics | Not supported. Topics are available only for SQL data sources that use NL2SQL. |

---

## Learn more

- [Data Agent concepts](/fabric/data-science/concept-data-agent)
- [Data agent context](data-agent-context.md)
- [Configuration best practices](/fabric/data-science/data-agent-configuration-best-practices)
- [End-to-end tutorial](/fabric/data-science/data-agent-end-to-end-tutorial)
- [Connect Azure AI Search Index](/fabric/data-science/data-agent-ai-search-index)
- [Add a Power BI semantic model](data-agent-semantic-model-sources.md)
