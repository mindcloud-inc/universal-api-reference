# Hedy: List Topics

Retrieves topics from Hedy.

```
POST https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-topics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hedy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hedy/actions/list-topics/run', {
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
      "color": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "dominantSessionType": "string",
      "iconName": "Ava Chen",
      "id": "string",
      "lastSessionDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "sessionCount": 1,
      "topicContext": "string",
      "topicContextUpdatedAt": "2026-05-07T12:00:00.000Z",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `createdAt` | date |  |
| `description` | string |  |
| `dominantSessionType` | string |  |
| `iconName` | string |  |
| `id` | string |  |
| `lastSessionDate` | date |  |
| `name` | string |  |
| `sessionCount` | number |  |
| `topicContext` | string |  |
| `topicContextUpdatedAt` | date |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Hedy API, this operation is `GET https://api.hedy.bot/topics` (base URL `https://api.hedy.bot`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-topics.md) for the provider-specific parameters and requirements.

