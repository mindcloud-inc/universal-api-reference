# Solana: Get Max Shred Insert Slot

Retrieves the max shred insert slot from Solana.

```
POST https://connect.mindcloud.co/v2/universal/apps/solana/actions/get-max-shred-insert-slot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Solana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solana/actions/get-max-shred-insert-slot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/solana/actions/get-max-shred-insert-slot/run', {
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
      "id": "string",
      "jsonrpc": "string",
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `jsonrpc` | string |  |
| `result` | number |  |

## Native endpoint

Through the native Solana API, this operation is `POST /` (base URL `https://api.mainnet-beta.solana.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-max-shred-insert-slot.md) for the provider-specific parameters and requirements.

