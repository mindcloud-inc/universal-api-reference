# CoinMarketCap: Get Cryptocurrency Price Performance Stats

Retrieves cryptocurrency price performance stats from CoinMarketCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-cryptocurrency-price-performance-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinMarketCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-cryptocurrency-price-performance-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-cryptocurrency-price-performance-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | CoinMarketCap cryptocurrency ID, for example 1. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CoinMarketCap API returns.

## Native endpoint

Through the native CoinMarketCap API, this operation is `GET /v2/cryptocurrency/price-performance-stats/latest` (base URL `https://pro-api.coinmarketcap.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cryptocurrency-price-performance-stats.md) for the provider-specific parameters and requirements.

