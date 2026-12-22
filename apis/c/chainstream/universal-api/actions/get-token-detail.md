# Chainstream: Get Token Detail

Retrieves token details from Chainstream.

```
POST https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-token-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chainstream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-token-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chain": "string",
    "tokenAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/get-token-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chain": "string",
      "tokenAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain` | string | yes | Supported blockchain chain |
| `tokenAddress` | string | yes | Token address |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "chain": "string",
      "decimals": 1,
      "extra": {},
      "imageUrl": "https://example.com",
      "marketData": {},
      "metadataAddress": "string",
      "name": "Ava Chen",
      "socialMedias": {},
      "stats": {},
      "symbol": "string",
      "tokenCreatedAt": 1,
      "tokenCreatedBlockHeight": "string",
      "tokenCreatedSlot": "string",
      "tokenCreatedTxSignature": "string",
      "tokenCreators": [
        {}
      ],
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `chain` | string |  |
| `decimals` | number |  |
| `extra` | object |  |
| `imageUrl` | string |  |
| `marketData` | object |  |
| `metadataAddress` | string |  |
| `name` | string |  |
| `socialMedias` | object |  |
| `stats` | object |  |
| `symbol` | string |  |
| `tokenCreatedAt` | number |  |
| `tokenCreatedBlockHeight` | string |  |
| `tokenCreatedSlot` | string |  |
| `tokenCreatedTxSignature` | string |  |
| `tokenCreators` | array<object> |  |
| `uri` | string |  |

## Native endpoint

Through the native Chainstream API, this operation is `GET /v2/token/:chain/:tokenAddress` (base URL `https://api.chainstream.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-token-detail.md) for the provider-specific parameters and requirements.

