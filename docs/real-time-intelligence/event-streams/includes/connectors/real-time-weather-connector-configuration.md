---
title: Add a real-time weather source to an eventstream
description: Include file that provides the common content for configuring a real-time weather for Fabric event streams and real-time hub.
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/21/2026
author: xujxu
ms.author: xujiang2
---

1. In the **Select a location to ingest real-time weather data** section, set the **Location**. Either select a point on the map or use **Search for a location**. The latitude and longitude of the selected location fill in automatically.

    > [!NOTE]
    > Weather data is available only for supported regions. Some areas, like oceans or remote zones, might not be covered. For more information, see [Azure Maps Weather service coverage](/azure/azure-maps/weather-coverage).

    :::image type="content" source="./media/real-time-weather-connector/select-location.png" alt-text="Screenshot that shows selecting location in the Connection setting page." lightbox="./media/real-time-weather-connector/select-location.png":::

1. Optionally, for **Location name**, enter a name that identifies this location's weather data in your stream. This name appears in the data payload.

    :::image type="content" source="./media/real-time-weather-connector/enter-location-name.png" alt-text="Screenshot that shows entering an optional location name." lightbox="./media/real-time-weather-connector/enter-location-name.png":::

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).


> [!IMPORTANT]
> By using this connector, you acknowledge and agree that:
>
> * Your use of this connector is subject to the applicable Azure Maps Product Terms and may only be used within Microsoft Fabric only.
> * Weather data may not be downloaded, exported, or streamed outside of Fabric.
>
> For more information, see [Azure Maps Product Terms](https://www.microsoft.com/licensing/terms/productoffering/onlineservices)
