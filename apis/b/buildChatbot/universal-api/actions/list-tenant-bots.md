# BuildChatbot: List Tenant Bots

Retrieves tenant bot records from BuildChatbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-tenant-bots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BuildChatbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-tenant-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-tenant-bots/run', {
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
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Bots mapped to the tenant. |

## Native endpoint

Through the native BuildChatbot API, this operation is `GET /user/bots` (base URL `https://api.buildchatbot.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tenant-bots.md) for the provider-specific parameters and requirements.

