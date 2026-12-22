---
title: HTTP connector for Fabric event streams
description: This file has the common content for configuring an HTTP connector for Fabric event streams and Real-Time hub. 
ms.reviewer: xujiang2
ms.topic: include
ms.date: 12/20/2026
ai-usage: ai-assisted
author: xujxu
ms.author: xujiang2
---

You can select one of the **Example public APIs** to get started quickly with predefined headers and parameters, or select **Exit** to configure your own custom HTTP connector.

### Use example public APIs

1. In the **Example public API** window, select an example public API to quickly set up the HTTP connector:

   :::image type="content" source="media/http-connector/select-example-api.png" alt-text="Screenshot that shows example API page." lightbox="media/http-connector/select-example-api.png":::

   * **Binance**. Get the latest Bitcoin price
   * **CoinGecko**. Get the current Bitcoin price in USD
   * **Transport for London**. Get live arrival predictions for a London station
   * **Alpha Vantage**. Get the real-time MSFT stock price
   * **OpenWeather**. Get the weather forecast for a location
   * **NewsAPI**. Get the latest business headlines in the US
   * **YouTube**. Get videos from the official Microsoft Build YouTube playlist
   * **GitHub**. Get newly opened issues from microsoft/fluentui ordered oldest-first

1. For APIs that require an API key, choose how to connect:

   - **Create a new connection**: Enter your API key. If you don't have one, select **Get API key** to apply for it. For **YouTube**, also select **Enable API** to enable the API for your key. The connector then automatically creates the Fabric cloud connection.
   - **Use existing connection**: Use a cloud connection that you already created for this API. You don't need to enter an API key.

   > [!IMPORTANT]
   > The **Binance** example API doesn't require an API key, but you're responsible for complying with its Terms of Use.

1. Select **Apply example** to prefill the required headers and parameters. If you already configured settings, the example might overwrite them. Select **Continue** to confirm.

1. Alternatively, select **Exit** to close the window and configure your own HTTP source from scratch.

The **Example public API** window opens automatically. To stop it from opening, select **Don't show this automatically**. You can reopen it anytime by selecting **Example public APIs** on the configuration page.

### Configure your own HTTP source

Follow the steps to configure your own HTTP source without an example API.

1. **Create a new connection**. Select **New connection** and enter the required properties for your HTTP source:

   :::image type="content" source="media/http-connector/new-connection.png" alt-text="Screenshot that shows where to select the new connection page." lightbox="media/http-connector/new-connection.png":::

   - **Base Url**: The base URL of the HTTP endpoint.
   - **Token Audience Uri (optional)**: The resource that the token is intended for.
   - **Connection name**: Enter a name for the connection.
   - **Authentication kind**: Currently, the HTTP connector only supports  `Anonymous`, `Basic`, and `API Key` authentication.
  
   :::image type="content" source="media/http-connector/connection-page.png" alt-text="Screenshot that shows the new connection page." lightbox="media/http-connector/connection-page.png":::

1. **Base url of HTTP endpoint**: Shows the base URL of the selected connection. This field is read-only.

1. **Request method**: Select `GET` or `POST`.

1. **Header** and **Parameters**: In each section, select **Add** to add a name and value pair. The connector sends headers as HTTP request headers and adds parameters to the request URL as query parameters.

   If you selected **API Key** authentication when you created the cloud connection, use the dynamic parameter **${apiKey}** in your headers or parameters to reference the API key. For example, to connect to CoinGecko, use the header: `x_cg_demo_api_key` = `${apiKey}`.

   You can also use the `${page}` and `${cursor}` dynamic parameters for pagination. For more information, see [Handle paginated APIs](#handle-paginated-apis).

   > [!IMPORTANT]
   > Don't enter your API key or other credentials in the headers or parameters.

1. **Request interval (s)**: Specifies the time in seconds to wait between consecutive requests; valid range is [1, 3600].

1. Expand **Advanced settings**, and configure these settings as needed:

   - **Maximum retries**: The maximum number of times the connector retries a request when an error occurs; valid range is [10, 100].
   - **Retry backoff (s)**: The time in seconds to wait following an error before the connector retries; valid range is [1, 3600].
   - **Retry status codes**: The HTTP error codes returned that prompt the connector to retry the request. Enter a comma-separated list of codes or range of codes. You can specify only 4xx and 5xx codes. Ranges are specified with a start and optional end code. For example:
     - `400-` includes all codes greater than or equal to 400.
     - `400-500` includes codes from 400 to 500, including 500.
     - `404,408,500-` prompts the connector to retry on 404 NOT FOUND, 408 REQUEST TIMEOUT, and all 5xx error codes.

     The connector retries only the status codes in this list. For any other error status code, the connector reports an error and doesn't retry the request.
   - **Response data JSON pointer**: A [JSON Pointer](<https://www.rfc-editor.org/rfc/rfc6901>) expression that selects the data to extract from the HTTP response body, such as `/data/items`. If you leave it empty, the connector uses the whole response body. If the selected value is an array, the connector sends each element as a separate event.
   - **Pagination method**: The pagination method that the API uses. Select `No pagination`, `Page`, or `Cursor`. For more information, see [Handle paginated APIs](#handle-paginated-apis).

   :::image type="content" source="media/http-connector/configure-connection-settings.png" alt-text="Screenshot that shows the configured settings." lightbox="media/http-connector/configure-connection-settings.png":::

### Handle paginated APIs

Some REST APIs return data in multiple pages instead of a single response. For example, an API might return 100 records in each response and require additional requests to retrieve the remaining records. To retrieve these pages, set **Pagination method** under **Advanced settings**, and add the matching dynamic parameter to your request.

#### Page-based pagination

Use page-based pagination when the API takes a page number in the request, such as `page=1`.

1. Set **Pagination method** to `Page`.
1. **Page initial value**: Enter the page number to start from.
1. **Page increment**: Enter the value to add to the page number for each subsequent request.
1. Add the `${page}` dynamic parameter where the API expects the page number. For example, add the parameter `page` = `${page}`.

Each poll requests one page. The next poll requests the next page number. The connector keeps track of the current page, so it doesn't start over from **Page initial value** in each poll.

For example, the **GitHub** example API uses page-based pagination with the parameter `page` = `${page}`.

#### Cursor-based pagination

Use cursor-based pagination when the API response includes a cursor or continuation token for the next page, such as `nextPageToken`.

1. Set **Pagination method** to `Cursor`.
1. **Cursor initial value**: Enter the cursor value to use for the first request.
1. **Cursor JSON pointer**: Enter a JSON Pointer expression that extracts the cursor value from the HTTP response body, such as `/nextPageToken`.
1. Add the `${cursor}` dynamic parameter where the API expects the cursor. For example, add the parameter `pageToken` = `${cursor}`.

In each poll, the connector uses the cursor from each response to request the next page, until a response doesn't include a cursor. The next poll starts again from **Cursor initial value**.

For example, the **YouTube** example API uses cursor-based pagination with the parameter `pageToken` = `${cursor}`, **Response data JSON pointer** `/items`, and **Cursor JSON pointer** `/nextPageToken`.

#### When pagination stops

In each poll, the connector stops requesting more pages when one of the following conditions is met:

- **Page-based pagination**: The connector receives a page. It requests only one page in each poll, and requests the next page in the next poll.
- **Cursor-based pagination**: The response doesn't include a cursor at the **Cursor JSON pointer**. The next poll starts again from **Cursor initial value**.
- **Both methods**: The response doesn't contain data at the **Response data JSON pointer**. The next poll requests the same page or cursor again.
- **Both methods**: The request fails with a status code that isn't in **Retry status codes**, or it still fails after **Maximum retries**.

#### Considerations

- Confirm that the API supports pagination before you configure it.
- Incorrect pagination or JSON pointer settings might cause missing or duplicated data.

### Stream or source details

[!INCLUDE [stream-source-details](./stream-source-details.md)]

### Review and connect

On the **Review + connect** screen, review the summary, and select **Add** (Eventstream) or **Connect** (Real-Time hub).

