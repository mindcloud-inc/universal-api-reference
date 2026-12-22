# Mempool: Get Transaction Status

Retrieves transaction confirmation status from Mempool.

```
POST https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-transaction-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mempool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-transaction-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "txid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-transaction-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "txid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `txid` | string | yes | Bitcoin transaction ID to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "block_hash": "string",
      "block_height": 1,
      "block_time": 1,
      "confirmed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `block_hash` | string |  |
| `block_height` | number |  |
| `block_time` | number |  |
| `confirmed` | boolean |  |

## Native endpoint

Through the native Mempool API, this operation is `GET /tx/[:txid]/status` (base URL `https://mempool.space/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-status.md) for the provider-specific parameters and requirements.

