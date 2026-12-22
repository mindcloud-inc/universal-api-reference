# BuildChatbot: List Recent Chat History

Retrieves recent chat history from BuildChatbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-recent-chat-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BuildChatbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-recent-chat-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-recent-chat-history/run', {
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
      ],
      "links": {},
      "page": 1,
      "perPage": 1,
      "primaryLiveChatIntegration": "string",
      "status": "string",
      "total": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Recent chat history rows. |
| `links` | object | Pagination links. |
| `page` | number | Current page. |
| `perPage` | number | Items per page. |
| `primaryLiveChatIntegration` | string | Primary live chat channel. |
| `status` | string | Provider response status. |
| `total` | number | Total result count. |
| `totalPages` | number | Total page count. |

## Native endpoint

Through the native BuildChatbot API, this operation is `GET /bot/chat-history/recent/` (base URL `https://api.buildchatbot.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recent-chat-history.md) for the provider-specific parameters and requirements.

