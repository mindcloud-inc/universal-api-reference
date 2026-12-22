# CoinCap: List Assets

Retrieves assets from CoinCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinCap `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-assets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/list-assets/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Search by asset slug or symbol. Example: `bitcoin`. |
| `ids` | string | no | Comma-separated asset IDs to include. Example: `bitcoin,ethereum`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changePercent24Hr": "string",
      "explorer": "string",
      "id": "string",
      "marketCapUsd": "string",
      "maxSupply": "string",
      "name": "Ava Chen",
      "priceUsd": "string",
      "rank": "string",
      "supply": "string",
      "symbol": "string",
      "tokens": {},
      "volumeUsd24Hr": "string",
      "vwap24Hr": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changePercent24Hr` | string |  |
| `explorer` | string |  |
| `id` | string |  |
| `marketCapUsd` | string |  |
| `maxSupply` | string |  |
| `name` | string |  |
| `priceUsd` | string |  |
| `rank` | string |  |
| `supply` | string |  |
| `symbol` | string |  |
| `tokens` | object |  |
| `volumeUsd24Hr` | string |  |
| `vwap24Hr` | string |  |

## Native endpoint

Through the native CoinCap API, this operation is `GET /assets` (base URL `https://rest.coincap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-assets.md) for the provider-specific parameters and requirements.

