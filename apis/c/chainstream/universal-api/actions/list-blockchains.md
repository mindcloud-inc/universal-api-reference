# Chainstream: List Blockchains

Retrieves supported blockchains from Chainstream.

```
POST https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/list-blockchains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chainstream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/list-blockchains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/list-blockchains/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "chainId": 1,
      "explorerUrl": "https://example.com",
      "name": "Ava Chen",
      "symbol": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chainId` | number |  |
| `explorerUrl` | string |  |
| `name` | string |  |
| `symbol` | string |  |

## Native endpoint

Through the native Chainstream API, this operation is `GET /v1/blockchain` (base URL `https://api.chainstream.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-blockchains.md) for the provider-specific parameters and requirements.

