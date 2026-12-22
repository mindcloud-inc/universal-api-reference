# Pencil Spaces: List Sessions



```
POST https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/list-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pencil Spaces `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/list-sessions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/list-sessions/run', {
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
      "attendees": [
        {}
      ],
      "recordings": [
        {}
      ],
      "sessionEndTime": "string",
      "sessionId": "string",
      "sessionStartTime": "string",
      "sessionStats": {},
      "sessionTitle": "string",
      "sessionVisibility": "string",
      "spaceId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendees` | array<object> |  |
| `recordings` | array<object> |  |
| `sessionEndTime` | string |  |
| `sessionId` | string |  |
| `sessionStartTime` | string |  |
| `sessionStats` | object |  |
| `sessionTitle` | string |  |
| `sessionVisibility` | string |  |
| `spaceId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Pencil Spaces API, this operation is `GET /analytics/sessions` (base URL `https://apis.pencilapp.com/public/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sessions.md) for the provider-specific parameters and requirements.

