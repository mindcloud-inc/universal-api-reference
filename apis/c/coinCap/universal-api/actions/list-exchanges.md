# CoinCap: List Exchanges

Retrieves exchanges from CoinCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-exchanges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinCap `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-exchanges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-exchanges/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "exchangeId": "string",
      "exchangeUrl": "https://example.com",
      "name": "Ava Chen",
      "percentTotalVolume": "string",
      "rank": "string",
      "socket": true,
      "tradingPairs": "string",
      "updated": 1,
      "volumeUsd": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exchangeId` | string |  |
| `exchangeUrl` | string |  |
| `name` | string |  |
| `percentTotalVolume` | string |  |
| `rank` | string |  |
| `socket` | boolean |  |
| `tradingPairs` | string |  |
| `updated` | number |  |
| `volumeUsd` | string |  |

## Native endpoint

Through the native CoinCap API, this operation is `GET /exchanges` (base URL `https://rest.coincap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-exchanges.md) for the provider-specific parameters and requirements.

