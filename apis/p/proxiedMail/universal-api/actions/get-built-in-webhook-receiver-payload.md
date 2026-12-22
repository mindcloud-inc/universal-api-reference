# ProxiedMail: Get Built-In Webhook Receiver Payload



```
POST https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/get-built-in-webhook-receiver-payload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProxiedMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/get-built-in-webhook-receiver-payload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "hash": "589cd2f2feb8c6eac279e778392ec873"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/get-built-in-webhook-receiver-payload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "hash": "589cd2f2feb8c6eac279e778392ec873"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hash` | string | yes | Example: `589cd2f2feb8c6eac279e778392ec873`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "isReceived": true,
      "method": "string",
      "payload": {
        "kind": "string",
        "source": "string",
        "timestamp": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `isReceived` | boolean |  |
| `method` | string |  |
| `payload.kind` | string |  |
| `payload.source` | string |  |
| `payload.timestamp` | string |  |
| `status` | string |  |

## Native endpoint

Through the native ProxiedMail API, this operation is `GET /callback/get/:hash` (base URL `https://proxiedmail.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-built-in-webhook-receiver-payload.md) for the provider-specific parameters and requirements.

