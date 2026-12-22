# Microsoft Teams: List Chats

Retrieves chats from Microsoft Teams.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-chats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Teams `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-chats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/list-chats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "chatType": "string",
      "createdDateTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "lastUpdatedDateTime": "2026-05-07T12:00:00.000Z",
      "onlineMeetingInfo": {},
      "tenantId": "string",
      "topic": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatType` | string | Type of chat. |
| `createdDateTime` | date | Timestamp at which the chat was created. |
| `id` | string | Unique identifier for the chat. |
| `lastUpdatedDateTime` | date | Timestamp at which the chat was last updated. |
| `onlineMeetingInfo` | object | Meeting information associated with the chat, when present. |
| `tenantId` | string | Microsoft Entra tenant identifier. |
| `topic` | string | Chat title or topic. |
| `webUrl` | string | URL for the chat in Microsoft Teams. |

## Native endpoint

Through the native Microsoft Teams API, this operation is `GET /v1.0/me/chats` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-chats.md) for the provider-specific parameters and requirements.

