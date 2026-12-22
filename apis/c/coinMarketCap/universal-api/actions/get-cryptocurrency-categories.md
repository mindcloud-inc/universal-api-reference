# CoinMarketCap: Get Cryptocurrency Categories

Retrieves cryptocurrency categories from CoinMarketCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-cryptocurrency-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinMarketCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-cryptocurrency-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-cryptocurrency-categories/run', {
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
| `limit` | string | no | Maximum number of categories to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avg_price_change": 1,
      "description": "string",
      "id": "string",
      "last_updated": "2026-05-07T12:00:00.000Z",
      "market_cap": 1,
      "market_cap_change": 1,
      "name": "Ava Chen",
      "num_tokens": 1,
      "title": "string",
      "volume": 1,
      "volume_change": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avg_price_change` | number |  |
| `description` | string |  |
| `id` | string |  |
| `last_updated` | date |  |
| `market_cap` | number |  |
| `market_cap_change` | number |  |
| `name` | string |  |
| `num_tokens` | number |  |
| `title` | string |  |
| `volume` | number |  |
| `volume_change` | number |  |

## Native endpoint

Through the native CoinMarketCap API, this operation is `GET /v1/cryptocurrency/categories` (base URL `https://pro-api.coinmarketcap.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-cryptocurrency-categories.md) for the provider-specific parameters and requirements.

