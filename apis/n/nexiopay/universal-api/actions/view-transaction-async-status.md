# Nexiopay: View transaction async status



```
POST https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-transaction-async-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nexiopay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-transaction-async-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "asyncTraceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-transaction-async-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "asyncTraceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asyncTraceId` | string | yes | Async trace ID returned by the transaction request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asyncTraceId": "string",
      "id": "string",
      "message": "string",
      "status": "string",
      "transactionStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asyncTraceId` | string | Async trace ID. |
| `id` | string | Nexio payment ID. |
| `message` | string | Nexio response message. |
| `status` | string | Async request status. |
| `transactionStatus` | string | Transaction status. |

## Native endpoint

Through the native Nexiopay API, this operation is `GET /pay/v3/transactionAsyncStatus/{asyncTraceId}` (base URL `https://api.nexiopaysandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-transaction-async-status.md) for the provider-specific parameters and requirements.

