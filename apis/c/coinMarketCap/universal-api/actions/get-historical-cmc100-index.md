# CoinMarketCap: Get Historical CMC100 Index

Retrieves historical CMC100 index values from CoinMarketCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-historical-cmc100-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinMarketCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-historical-cmc100-index/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-historical-cmc100-index/run', {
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
| `count` | string | no | Number of historical CMC100 points to return. |
| `interval` | string | no | Historical interval such as daily. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "constituents": [
        {
          "id": 1,
          "name": "Ava Chen",
          "symbol": "string",
          "url": "https://example.com",
          "weight": 1
        }
      ],
      "update_time": "2026-05-07T12:00:00.000Z",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `constituents[].id` | number |  |
| `constituents[].name` | string |  |
| `constituents[].symbol` | string |  |
| `constituents[].url` | string |  |
| `constituents[].weight` | number |  |
| `update_time` | date |  |
| `value` | number |  |

## Native endpoint

Through the native CoinMarketCap API, this operation is `GET /v3/index/cmc100-historical` (base URL `https://pro-api.coinmarketcap.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-historical-cmc100-index.md) for the provider-specific parameters and requirements.

