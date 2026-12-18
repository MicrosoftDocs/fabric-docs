---
title: Microsoft Fabric Overview for US Government GCC
description: Learn how Commercial Microsoft Fabric empowers US Government GCC customers with unified analytics, AI-ready data, and secure, separate cloud environments.
ms.date: 11/30/2026
ms.topic: overview
---

# What is Commercial Microsoft Fabric for US Government GCC customers?

Commercial Microsoft Fabric for US Government GCC customers provides eligible Microsoft 365 Government Community Cloud (GCC) organizations with access to the full Microsoft Fabric platform—authorized at FedRAMP High—in the Microsoft commercial cloud. This solution allows users to leverage advanced data and analytics capabilities while keeping Power BI in the GCC environment. Users sign in with their existing Microsoft Entra credentials, but the GCC and Commercial Fabric environments remain fully separate.

This overview explains what Commercial Fabric for GCC is, how it works, who it is intended for, the amendment requirements, licensing, and key limitations.

:::image type="content" source="media/us-government-community-cloud-medium/microsoft-fabric-platform-overview.png" alt-text="Diagram showing Microsoft Fabric's SaaS foundation supporting various analytics experiences.":::

## Unified data and analytics platform

Microsoft Fabric unifies data integration, engineering, data science, data warehousing, real-time intelligence, and business intelligence into a single SaaS platform. This consolidation simplifies your organization's data estate, reducing the need to manage multiple disconnected technologies.

At the core of Fabric is OneLake, a unified logical data lake that enables teams to access and collaborate on the same data across different analytics workloads. This approach minimizes data silos, unnecessary data movement, and duplication, making trusted data easier to discover and use.

Fabric also accelerates the path from data to insight. With Power BI deeply integrated, data engineers, analysts, data scientists, and business users can collaborate on the same platform, streamlining the journey from data ingestion and preparation to actionable insights.

The platform is designed as a foundation for enterprise AI. By bringing together structured and unstructured data and making it accessible and governed, Fabric enables machine learning, copilots, agents, and other AI-powered solutions.

Organizations benefit from simplified governance and operations, establishing consistent approaches to administration, security, governance, monitoring, and capacity management across a common platform.

For government agencies, Commercial Fabric supports connecting data across organizational boundaries, accelerating mission insights, enabling AI, and helping people make better decisions faster.

## Dual environment architecture

Eligible GCC customers operate with two fully isolated environments, accessed with a single identity:

- **Power BI in GCC:** Your existing Power BI for US Government service, with all GCC compliance commitments.
- **Microsoft Fabric in Commercial:** The full Fabric platform—including Power BI, OneLake, Copilot, and all Fabric workloads—running in the Microsoft commercial cloud. Fabric is FedRAMP High authorized in this environment.

Each environment has its own URL, workspaces, items, settings, and capacity. There is no automatic sharing or synchronization between them.

| **Capability**                     | **Power BI in GCC**                                            | **Microsoft Fabric in Commercial**                                                                                                                                                                                                                                             |
|------------------------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cloud                              | Microsoft 365 Government Community Cloud                       | Microsoft commercial cloud                                                                                                                                                                                                                                                     |
| Sign-in URL                        | https://app.powerbigov.us                                      | https://app.fabric.microsoft.com                                                                                                                                                                                                                                               |
| Identity                           | Microsoft Entra tenant credentials                             | Same Microsoft Entra tenant credentials                                                                                                                                                                                                                                        |
| Fabric workloads, OneLake, Copilot | Not available                                                  | Available                                                                                                                                                                                                                                                                      |
| Compliance commitments             | GCC commitments                                                | FedRAMP High authorized. GCC commitments don't apply. For CJIS, DFAR, and CMMC, see [Microsoft Fabric for US Government GCC High](us-government-community-cloud-high.md) |
| Licenses and capacity              | GCC Power BI Pro, Premium Per User (PPU), and Premium capacity | Equivalent commercial entitlements for existing Power BI GCC investments after signing the amendment. Fabric capacity in Azure Commercial.                                                                                              |
| Content and settings               | Stay in GCC                                                    | Stay in Commercial. No automatic synchronization or discovery between environments.                                                                                                                                                                                            |

You can choose to:
- Continue using Power BI in GCC only (optional).
- Use Fabric, including Power BI, in Commercial only (by manually migrating content from GCC).
- Use both environments in parallel.

## Amendment requirements

Commercial Fabric operates outside the GCC compliance boundary, under separate commercial terms. GCC services include government cloud commitments such as enhanced personnel background screening, but these do not extend to Commercial Fabric. The amendment acknowledges this difference and records your decision to use the service. Microsoft enables Commercial Fabric access only after you sign the amendment.

Commercial Fabric is a commercial service. After signing the amendment, Microsoft enables it for your GCC tenant and provides your GCC-licensed users with commercial Fabric and Power BI license entitlements. The amendment applies only to Commercial Fabric; your existing GCC commitments remain unchanged.

### What the amendment covers

| **Topic**                             | **What it means for you**                                                                                                                                                                                                                                                                            |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Eligibility and access                | Maintain active subscriptions to qualifying GCC services. Licensed users can access Commercial Fabric where enabled.                                                                                                                                             |
| Nature of the service                 | Commercial Fabric is a commercial cloud service, separate from GCC services and compliance boundaries.                                                                                                                                                         |
| Applicable terms                      | Commercial product terms and Online Services terms govern usage, not GCC-specific commitments (except where the amendment states otherwise).                                                                                                                     |
| Compliance and regulatory positioning | Commercial Fabric is FedRAMP High authorized in Azure commercial cloud. This is separate from the Microsoft 365 GCC package; Microsoft does not represent that Commercial Fabric meets GCC, GCC High, or DoD requirements. Customers are responsible for understanding the difference. |
| Data processing and transfer          | Data accessed or processed through Commercial Fabric can leave the GCC environment and be processed in the commercial cloud. Data can also flow to other Microsoft or third-party services if configured.                                                     |
| Your responsibility                   | You must determine whether using Commercial Fabric complies with your applicable laws, regulations, and internal policies.                                                                                                                                     |
| Separation from GCC commitments       | GCC commitments for data residency, personnel, and compliance do not apply to Commercial Fabric.                                                                                                                                                              |
| Third-party and integrated services   | Commercial Fabric can connect to non-GCC and third-party services, and to other Microsoft services under separate terms. Microsoft is not responsible for their compliance posture.                                                                            |
| Term and termination                  | The amendment remains in effect while you use Commercial Fabric or until terminated under your agreement. If the amendment expires or is revoked, Microsoft removes commercial entitlements and access ends.                                                  |

### How to accept the amendment

1. Contact your Microsoft account team or licensing partner and request Commercial Fabric access for GCC.
1. Review the amendment with your legal and procurement teams.
1. Sign the amendment. This applies to both new and existing Power BI Pro and PPU customers. Your seller attaches it to the order for the Fabric entitlement.
1. After signing and processing, users receive commercial entitlements, including those mapped from existing GCC Pro and PPU licenses.

## Eligibility, licensing, and subscriptions

### Eligibility

- Your organization must have an active Microsoft 365 GCC tenant with qualifying Power BI licenses.
- Your organization must sign the Commercial Fabric for GCC amendment.
- You can use Azure commercial for Fabric capacity with your existing commercial Azure subscription or by creating a new one.

GCC High and DoD organizations are not included automatically. See [Microsoft Fabric for US Government GCC High customers](us-government-community-cloud-high.md).

### Licenses

Every user working with Fabric requires a per-user license, even if your organization purchases capacity. Your GCC user licenses are mapped to separate commercial entitlements; no additional commercial licenses are needed if you have existing GCC Power BI licenses.

| **License or entitlement**                               | **What it covers**                                                                                                      | **How you get it**                                                                                       |
|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Fabric (Free) for Government                             | Sign in to Commercial Fabric. Create and share non-Power BI Fabric items when a workspace is backed by Fabric capacity. | Provisioned after signing the amendment, at no additional charge.                                        |
| Power BI Pro (commercial entitlement)                    | Create, publish, and share Power BI content in Commercial Fabric.                                                       | Mapped 1:1 from GCC Power BI Pro licenses, including qualifying G5-based Pro. No additional charge.      |
| Power BI Premium Per User (PPU) (commercial entitlement) | Premium features on a per-user basis in Commercial Fabric.                                                              | Mapped 1:1 from GCC PPU licenses. No additional charge.                                                  |
| Fabric capacity (F SKU) | Pooled compute for all Fabric workloads, F2 to F8192. | Purchased separately in a commercial Azure subscription. Pay-as-you-go or reservation. |

> [!NOTE]
> GCC licenses and GCC Premium capacity remain in GCC and do not work in Commercial Fabric. Commercial entitlements do not work in GCC. Fabric capacity alone does not enable Power BI authoring; users still need a Pro or PPU entitlement to author and share Power BI content. For general licensing concepts, see [Understand Microsoft Fabric licenses](licenses.md).

### Subscriptions and capacity

Create Fabric capacity in your commercial Azure subscription, selecting the region, size, and capacity admin. Ensure the Microsoft Fabric resource provider is enabled in your subscription. Commercial Fabric workloads run on commercial Fabric capacity (F SKU or Power BI Premium capacity in Commercial).

## Region availability

Fabric capacities run in Azure public cloud regions. You choose the region for each capacity, which determines where its workspaces and data are processed and stored. Most government customers select US regions. For the current list of regions and workload availability, see [Fabric region availability](../admin/region-availability.md).

> [!NOTE]
> Commercial Fabric is not hosted in Azure Government regions such as US Gov Virginia or US Gov Texas.

## Feature availability

Commercial Fabric for GCC customers offers the same functionality as Fabric for public customers, with no reduction in features. For the full list, see the [Microsoft Fabric documentation](../index.yml).

| **Capability**                                                                                                    | **Power BI in GCC** | **Commercial Fabric**                      |
|-------------------------------------------------------------------------------------------------------------------|---------------------|--------------------------------------------|
| Power BI reports, dashboards, semantic models                                                                     | Available           | Available                                  |
| Fabric workloads (Data Engineering, Data Factory, Data Warehouse, Data Science, Real-Time Intelligence, and more) | Not available       | Available                                  |
| OneLake, Direct Lake, Data Agent, Copilot                                                                         | Not available       | Available                                  |
| Compliance commitments                                                                                            | GCC                 | Commercial terms. FedRAMP High authorized. |

## Working across both environments

- **Separate content:** Content in one environment is not searchable or visible in the other, maintaining compliance boundaries.
- **Separate settings:** Admin and governance settings are not synchronized; admins must configure both environments separately.
- **Moving data:** Use standard protocols, APIs, or SQL endpoints to expose Commercial Fabric data to Power BI in GCC. There are no native connectors or privileged integrations; you must establish and maintain these connections.
- **OneDrive, SharePoint, and Office files:** Files can be moved between GCC Office locations and a Commercial Fabric workspace, with a warning and confirmation required.
- **Auditing:** Activity from both environments is captured in Microsoft Purview for GCC.

## Compliance and security

Commercial Fabric is FedRAMP High authorized in the Azure commercial cloud, but does not include the additional commitments provided by GCC. Review the differences before deciding to use it.

| **Area**                      | **GCC**                                                                                               | **Commercial Fabric**                                                                          |
|-------------------------------|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Authorization                 | Microsoft 365 GCC commitments                                                                         | FedRAMP High authorization for Azure commercial                                                |
| Data residency and processing | Within the GCC environment                                                                            | In the commercial cloud region you choose. Microsoft does not extend GCC residency commitments. |
| Personnel screening           | GCC screening commitments                                                                             | GCC screening commitments do not apply                                                          |
| Regulatory frameworks         | Includes commitments such as CJIS and DFARS (see the Microsoft 365 US Government service description) | Not designed to meet CJIS, DFARS, or CMMC requirements. Do not assume it satisfies them.        |
| Terms                         | GCC contract terms                                                                                    | Commercial product terms and Online Services terms, plus the amendment                         |

You are responsible for determining whether Commercial Fabric meets your legal, regulatory, and policy obligations. If your data is subject to CJIS or similar requirements, do not use Commercial Fabric for it unless your compliance team has approved that use.

## Signing in and API endpoints

Use different URLs for each environment, signing in with the same Microsoft Entra credentials.

| **Environment**                | **URL**                          |
|--------------------------------|----------------------------------|
| Power BI in GCC                | https://app.powerbigov.us        |
| Microsoft Fabric in Commercial | https://app.fabric.microsoft.com |

### API endpoints

| **API**           | **GCC endpoint**          | **Commercial endpoint**          |
|-------------------|---------------------------|----------------------------------|
| Power BI REST API | `https://api.powerbigov.us` | `https://api.powerbi.com`          |
| Fabric REST API   | Not available             | `https://api.fabric.microsoft.com` |

## Related content

- [Microsoft Fabric for US Government GCC High customers](us-government-community-cloud-high.md)
- [Power BI for US government customers](powerbi/service-government-us-overview.md)
- [Understand Microsoft Fabric licenses](licenses.md)
- [Fabric region availability](../admin/region-availability.md)
