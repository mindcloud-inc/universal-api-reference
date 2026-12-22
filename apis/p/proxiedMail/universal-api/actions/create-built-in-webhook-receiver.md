# ProxiedMail: Create Built-In Webhook Receiver



```
POST https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/create-built-in-webhook-receiver/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProxiedMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/create-built-in-webhook-receiver/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/create-built-in-webhook-receiver/run', {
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
      "callUrl": "https://example.com",
      "getUrl": "https://example.com",
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callUrl` | string |  |
| `getUrl` | string |  |
| `id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native ProxiedMail API, this operation is `POST /callback` (base URL `https://proxiedmail.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-built-in-webhook-receiver.md) for the provider-specific parameters and requirements.

