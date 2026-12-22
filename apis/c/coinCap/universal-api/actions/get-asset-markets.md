# CoinCap: Get Asset Markets

Retrieves markets for an asset from CoinCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-asset-markets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinCap `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-asset-markets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "bitcoin"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinCap/actions/get-asset-markets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "bitcoin"
    },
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
| `slug` | string | yes | The asset slug to retrieve markets for. Example: `bitcoin`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseId": "string",
      "baseSymbol": "string",
      "exchangeId": "string",
      "priceUsd": "string",
      "quoteId": "string",
      "quoteSymbol": "string",
      "volumePercent": "string",
      "volumeUsd24Hr": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseId` | string |  |
| `baseSymbol` | string |  |
| `exchangeId` | string |  |
| `priceUsd` | string |  |
| `quoteId` | string |  |
| `quoteSymbol` | string |  |
| `volumePercent` | string |  |
| `volumeUsd24Hr` | string |  |

## Native endpoint

Through the native CoinCap API, this operation is `GET /assets/:slug/markets` (base URL `https://rest.coincap.io/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-asset-markets.md) for the provider-specific parameters and requirements.

