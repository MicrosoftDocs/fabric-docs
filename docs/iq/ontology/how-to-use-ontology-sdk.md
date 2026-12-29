---
title: Fabric IQ Ontology .NET SDK (Preview)
description: Learn how to install, authenticate, and use the Microsoft Fabric IQ Ontology .NET SDK (preview) to manage ontology items and author ontology models.
author: NateLehman
ms.author: nalehman
ms.reviewer: svredevoogd
ms.topic: how-to
ms.date: 12/18/2026
ai-usage: ai-assisted
---

# Fabric IQ Ontology .NET SDK (preview)

The Microsoft Fabric IQ Ontology SDK for .NET (`Microsoft.Fabric.Ontology.Sdk`) provides programmatic access to create and manage ontology (preview) items and author or update their models in .NET. Use the SDK when you want code-first authoring, repeatable deployment pipelines, or automated model updates without using the Fabric portal. Source code, release notes, and runnable samples are available in the [`microsoft/fabric-iq-ontology-sdk-net`](https://github.com/microsoft/fabric-iq-ontology-sdk-net) repository on GitHub. If you're new to ontology concepts such as entity types, properties, relationships, rules, and data bindings, start with the [ontology (preview) overview](overview.md).

> [!IMPORTANT]
> `Microsoft.Fabric.Ontology.Sdk` is in [preview](../../fundamentals/preview.md). Prerelease versions of the SDK might introduce minor breaking changes before the `1.0.0` general availability release. Preview releases ship without a service-level agreement (SLA). Support for this open-source SDK comes through GitHub rather than Microsoft Support: see [Support](#support).

## Key capabilities

The `Microsoft.Fabric.Ontology.Sdk` package brings ontology item lifecycle operations and typed model authoring together in one client library:

- **Ontology item management:** Create, retrieve, list, and delete ontology items in a Fabric workspace, including optional sensitivity label configuration through `CreateOntologyOptions` and `OntologySensitivityLabelSettings`.
- **In-memory model authoring:** Read, edit, clone, and serialize ontology definitions in memory by using `OntologyModel` and `OntologyModelSerializer`.
- **Typed domain modeling:** Author entity types (`OntologyEntity`), properties (`OntologyEntityProperty` and `OntologyReusableProperty`), relationships (`OntologyEntityRelationship`), namespaces (`OntologyNamespace`), inheritance, business rules (`OntologyRule`), metrics, and resource links in C#.
- **Data source bindings:** Connect ontology tables and entity properties to lakehouses, warehouses, eventhouses, KQL databases, SQL databases in Fabric, external SQL databases, and Power BI semantic models through `OntologyTableSourceBinding` without copying enterprise data.

## Management plane and runtime

The .NET SDK is a management and authoring client built on the Fabric public REST API. One `OntologyClient` instance handles both `v1` ontology item lifecycle routes and `/model` definition reads and updates.

Authoring an ontology is separate from consuming it at runtime. After you create an ontology item and populate its `OntologyModel`, AI agents and applications consume that business context through runtime surfaces such as the [ontology MCP server](how-to-use-ontology-mcp-server.md) or [supported agent integrations](concepts-agent-integration.md).

## Prerequisites

Before you install and run the SDK, complete the following prerequisites:

- Use a [Fabric workspace](../../fundamentals/create-workspaces.md) backed by a Microsoft Fabric-enabled [capacity](../../enterprise/licenses.md#capacity) in a [supported Fabric region](../../admin/region-availability.md).
- Confirm that **Users can create Fabric items** and **Users can create ontology (preview) items** are [enabled on your Fabric tenant](overview-tenant-settings.md).
- Create or select an ontology item in the [new ontology experience](overview.md#migrate-from-old-experience) when reading or updating models.
- Install a [.NET SDK](/dotnet/core/sdk) targeting a runtime compatible with `.NET Standard 2.0`, such as `.NET 8.0` or later.
- Sign in with a Microsoft Entra user account, or configure a [service principal or managed identity](/rest/api/fabric/articles/identity-support) that has permission to create and edit ontology items in the target workspace (the **Contributor** workspace role or higher).
- If you authenticate with a service principal or managed identity, confirm that [**Service principals can call Fabric public APIs**](../../admin/service-admin-portal-developer.md#service-principals-can-call-fabric-public-apis) is enabled for its security group.

## Install the SDK

The SDK is published on NuGet as [`Microsoft.Fabric.Ontology.Sdk`](https://www.nuget.org/packages/Microsoft.Fabric.Ontology.Sdk). Add the SDK package and [`Azure.Identity`](https://www.nuget.org/packages/Azure.Identity) to your .NET project:

```dotnetcli
dotnet add package Microsoft.Fabric.Ontology.Sdk --prerelease
dotnet add package Azure.Identity
```

## Authenticate to Fabric

`OntologyClient` accepts any `Azure.Core.TokenCredential`, such as [`DefaultAzureCredential`](/dotnet/api/azure.identity.defaultazurecredential). Pass the Fabric API base endpoint (`https://api.fabric.microsoft.com`) and your credential when creating the client:

```csharp
using Azure.Identity;
using Microsoft.Fabric.Ontology.Sdk;

var credential = new DefaultAzureCredential();
var client = new OntologyClient(
    new Uri("https://api.fabric.microsoft.com"),
    credential);
```

> [!NOTE]
> For local development, sign in with the Azure CLI (`az login`), Visual Studio, or another credential source supported by `DefaultAzureCredential`. For automated workloads, configure a [service principal or managed identity](/rest/api/fabric/articles/identity-support) with **Contributor** (or higher) access to the target workspace. Confirm that [**Service principals can call Fabric public APIs**](../../admin/service-admin-portal-developer.md#service-principals-can-call-fabric-public-apis) allows the identity.

## Manage ontology items

Use `OntologyClient` to create, list, inspect, and delete ontology items in a workspace. `CreateOntologyAsync` creates an empty ontology item; populate or update its definition separately with `ReplaceOntologyModelAsync`.

```csharp
using Azure;
using Microsoft.Fabric.Ontology.Sdk.Models;

Guid workspaceId = Guid.Parse("<workspace-id>");

Response<OntologyItem> created = await client.CreateOntologyAsync(
    workspaceId,
    "Equipment",
    new CreateOntologyOptions
    {
        Description = "Equipment and operating sites"
    });

OntologyItem item = created.Value;
Console.WriteLine($"Created ontology: {item.DisplayName} ({item.Id})");

await foreach (OntologyItem ontology in client.ListOntologiesAsync(workspaceId))
{
    Console.WriteLine($"{ontology.DisplayName}: {ontology.Id}");
}

Response<OntologyItem> fetched = await client.GetOntologyItemAsync(workspaceId, item.Id);
Console.WriteLine($"Fetched description: {fetched.Value.Description}");

await client.DeleteOntologyAsync(workspaceId, item.Id);
```

If your organization requires Microsoft Purview Information Protection sensitivity labels on workspace items, set `SensitivityLabelSettings` on `CreateOntologyOptions` by passing an `OntologySensitivityLabelSettings` instance with your label GUID.

## Read and update an ontology model

Call `GetOntologyModelAsync` to load an ontology's current `OntologyModel` into memory. Modify its entities or bindings, and call `ReplaceOntologyModelAsync` to validate and commit the updated model back to Fabric. The following example updates an existing ontology that already contains a `Pump` entity:

```csharp
using Azure;
using Microsoft.Fabric.Ontology.Sdk.Models;

Guid workspaceId = Guid.Parse("<workspace-id>");
Guid ontologyId = Guid.Parse("<ontology-id>");

Response<OntologyModel> response =
    await client.GetOntologyModelAsync(workspaceId, ontologyId);

OntologyModel model = response.Value;
OntologyEntity pump = model.Entities.Single(entity => entity.Name == "Pump");
pump.Description = "Industrial pump";

Operation<OntologyModel> update = await client.ReplaceOntologyModelAsync(
    WaitUntil.Completed,
    workspaceId,
    ontologyId,
    model);

OntologyModel updatedModel = update.Value;
```

`ReplaceOntologyModelAsync` replaces the entire ontology model and isn't retried automatically by the SDK. Avoid concurrent read-modify-write sessions against the same ontology item. The returned `Operation<OntologyModel>.Value` holds the `OntologyModel` committed by that write, including server-assigned lineage tags. Always use `update.Value` as the starting point for subsequent edits in the same session.

### Explore data bindings, rules, and validation samples on GitHub

For end-to-end authoring scenarios beyond basic item and model updates, see the documentation and runnable walkthroughs in the [`microsoft/fabric-iq-ontology-sdk-net` repository on GitHub](https://github.com/microsoft/fabric-iq-ontology-sdk-net):

- **[Repository README](https://github.com/microsoft/fabric-iq-ontology-sdk-net#readme):** Covers binding source tables with `OntologyTableSourceBinding` (lakehouses, warehouses, eventhouses, KQL databases, SQL databases in Fabric, external SQL databases, and semantic models), authoring namespaces, reusable properties, entity inheritance, business rules, correlation-header logging, and telemetry configuration.
- **[Author and write a model (`Sample2_CreateOntologyWithDefinition.md`)](https://github.com/microsoft/fabric-iq-ontology-sdk-net/blob/main/samples/Sample2_CreateOntologyWithDefinition.md):** Creates a new ontology item, builds a table-backed `OntologyModel` from scratch, and commits it with `ReplaceOntologyModelAsync`.
- **[Update an existing model (`Sample3_UpdateExistingOntology.md`)](https://github.com/microsoft/fabric-iq-ontology-sdk-net/blob/main/samples/Sample3_UpdateExistingOntology.md):** Reads an existing ontology model, edits entities in memory, and writes the updated model back to Fabric.
- **[Error handling and validation (`Sample4_ErrorHandling.md`)](https://github.com/microsoft/fabric-iq-ontology-sdk-net/blob/main/samples/Sample4_ErrorHandling.md):** Shows how to handle service-side validation errors (`ErrorCode == "InvalidOntologyModel"`), HTTP `409` write conflicts, and post-commit readback failures marked with `Exception.Data["OntologyModelWriteCommitted"]`.

## Support

Support for the open-source `Microsoft.Fabric.Ontology.Sdk` library is available exclusively through GitHub resources. Microsoft Support plans and Microsoft Fabric Support tickets don't cover this library. For full details, see [`SUPPORT.md` on GitHub](https://github.com/microsoft/fabric-iq-ontology-sdk-net/blob/main/SUPPORT.md):

- Report `.NET` SDK bugs and feature requests in [GitHub Issues](https://github.com/microsoft/fabric-iq-ontology-sdk-net/issues).
- Ask questions about using the `.NET` SDK in [GitHub Discussions](https://github.com/microsoft/fabric-iq-ontology-sdk-net/discussions).
- Contact [Microsoft Fabric Support](https://support.fabric.microsoft.com/) or check [Microsoft Fabric known issues](https://support.fabric.microsoft.com/known-issues/) for underlying Fabric platform or Ontology service issues (such as availability, tenant settings, or capacity).

## Related content

- [What is ontology (preview)?](overview.md)
- [Data binding in ontology (preview)](how-to-bind-data.md)
- [Consume ontology (preview) as an MCP server](how-to-use-ontology-mcp-server.md)
- [Fabric IQ Ontology SDK for .NET on GitHub](https://github.com/microsoft/fabric-iq-ontology-sdk-net)
- [Microsoft.Fabric.Ontology.Sdk on NuGet](https://www.nuget.org/packages/Microsoft.Fabric.Ontology.Sdk)
- [Ontology REST API](/rest/api/fabric/ontology/items)
