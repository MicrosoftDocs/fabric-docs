---
title: Description and prerequisites for Real-time weather source
description: The include file provides description, a note, and prerequisites for using a Real-time weather source.
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/21/2026
author: xujxu
ms.author: xujiang2
---

The real-time weather connector allows you to ingest live weather data from a selected location into Eventstream. It provides real-time weather conditions such as precipitation, temperature, and wind for a specified set of coordinates. This data is updated **every minute** to ensure timely insights.

Azure Maps Weather service powers the weather data. The cost of using Azure Maps is included in the connector's capacity consumption, so you don't need to set up a separate Azure Maps account or service within your Azure subscription. To learn more about Azure Maps, see [What is Azure Maps?](/azure/azure-maps/about-azure-maps).

## Prerequisites

- A workspace with **Fabric** capacity or **Fabric Trial** workspace type.
- Access to the workspace with **Contributor** or higher workspace roles.
- If you don't have an eventstream, follow the guide to [create an eventstream](../../create-manage-an-eventstream.md).

In addition, the following [tenant switches](../../../../admin/about-tenant-settings.md) must be enabled in **OneLake catalog** > **Govern** > **Configurations** > **Tenant settings**:

- [Users can use Azure Maps services](../../../../admin/map-settings.md)
- [Users can use Azure Maps Weather Services](https://go.microsoft.com/fwlink/?linkid=2340279). By enabling this setting, you consent to share your selected location with Azure Maps and AccuWeather to retrieve real-time weather information.

:::image type="content" source="media/real-time-weather-connector/weather-tenant-setting.png" alt-text="Screenshot that shows weather tenant setting." lightbox="media/real-time-weather-connector/weather-tenant-setting.png":::


