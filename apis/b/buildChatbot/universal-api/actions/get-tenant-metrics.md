# BuildChatbot: Get Tenant Metrics

Retrieves tenant usage metrics from BuildChatbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/get-tenant-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BuildChatbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/get-tenant-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/get-tenant-metrics/run', {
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
      "characters": {},
      "chatbots": {},
      "messages": {},
      "qaLimit": {},
      "storage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `characters` | object | Tenant character quota and usage. |
| `chatbots` | object | Tenant chatbot quota and usage. |
| `messages` | object | Tenant message quota and usage. |
| `qaLimit` | object | Tenant question-answer limits. |
| `storage` | object | Tenant storage quota and usage. |

## Native endpoint

Through the native BuildChatbot API, this operation is `GET /user/get_all_tenant_metrics` (base URL `https://api.buildchatbot.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tenant-metrics.md) for the provider-specific parameters and requirements.

