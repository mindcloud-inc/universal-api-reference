# Nexiopay: View terminal transaction status



```
POST https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-terminal-transaction-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nexiopay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-terminal-transaction-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "terminalRequestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-terminal-transaction-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "terminalRequestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `terminalRequestId` | string | yes | Terminal request ID returned by a terminal transaction request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "currency": "string",
      "id": "string",
      "status": "string",
      "terminalRequestId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number | Transaction amount. |
| `currency` | string | Transaction currency. |
| `id` | string | Nexio payment ID. |
| `status` | string | Terminal transaction status. |
| `terminalRequestId` | string | Terminal request ID. |

## Native endpoint

Through the native Nexiopay API, this operation is `GET /pay/v3/processFromTerminal/{terminalRequestId}` (base URL `https://api.nexiopaysandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-terminal-transaction-status.md) for the provider-specific parameters and requirements.

