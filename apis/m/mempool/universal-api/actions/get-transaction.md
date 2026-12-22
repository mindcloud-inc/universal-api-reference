# Mempool: Get Transaction

Retrieves full transaction details from Mempool.

```
POST https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mempool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-transaction/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-transaction/run', {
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
      "fee": 1,
      "locktime": 1,
      "sigops": 1,
      "size": 1,
      "status": {},
      "txid": "string",
      "version": 1,
      "vin": [
        {}
      ],
      "vout": [
        {}
      ],
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fee` | number |  |
| `locktime` | number |  |
| `sigops` | number |  |
| `size` | number |  |
| `status` | object |  |
| `txid` | string |  |
| `version` | number |  |
| `vin` | array<object> |  |
| `vout` | array<object> |  |
| `weight` | number |  |

## Native endpoint

Through the native Mempool API, this operation is `GET /tx/[:txid]` (base URL `https://mempool.space/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction.md) for the provider-specific parameters and requirements.

