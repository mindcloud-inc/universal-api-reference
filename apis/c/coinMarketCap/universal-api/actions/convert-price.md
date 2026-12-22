# CoinMarketCap: Convert Price

Converts amounts between currencies using CoinMarketCap pricing.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/convert-price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinMarketCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/convert-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/convert-price/run', {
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
| `amount` | string | no | Amount to convert. |
| `convert` | string | no | Target conversion currency symbol, for example USD. |
| `symbol` | string | no | Source cryptocurrency symbol, for example BTC. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "id": 1,
      "last_updated": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "quote": {
        "USD": {
          "last_updated": "2026-05-07T12:00:00.000Z",
          "price": 1
        }
      },
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `id` | number |  |
| `last_updated` | date |  |
| `name` | string |  |
| `quote.USD.last_updated` | date |  |
| `quote.USD.price` | number |  |
| `symbol` | string |  |

## Native endpoint

Through the native CoinMarketCap API, this operation is `GET /v2/tools/price-conversion` (base URL `https://pro-api.coinmarketcap.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-price.md) for the provider-specific parameters and requirements.

