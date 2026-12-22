# Blockscout: Get Transaction Info

Retrieves a transaction's details from Blockscout.

```
POST https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-transaction-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Blockscout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-transaction-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transaction_hash_param": "0x9cf935b572365d677a8021c81ca23ee9d4d41b8dc637537f58827754fb127fa3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-transaction-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transaction_hash_param": "0x9cf935b572365d677a8021c81ca23ee9d4d41b8dc637537f58827754fb127fa3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chain_id` | string | no | Default: `10`. |
| `transaction_hash_param` | string | yes | Transaction hash to retrieve. Default: `0x9cf935b572365d677a8021c81ca23ee9d4d41b8dc637537f58827754fb127fa3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "block_number": 1,
      "hash": "string",
      "method": "string",
      "status": "string",
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `block_number` | number |  |
| `hash` | string |  |
| `method` | string |  |
| `status` | string |  |
| `timestamp` | date |  |

## Native endpoint

Through the native Blockscout API, this operation is `GET /:chain_id/api/v2/transactions/:transaction_hash_param` (base URL `https://api.blockscout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-info.md) for the provider-specific parameters and requirements.

