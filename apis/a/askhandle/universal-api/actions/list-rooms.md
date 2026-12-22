# AskHandle: List Rooms

Retrieves room records from your AskHandle account.

```
POST https://connect.mindcloud.co/v2/universal/apps/askhandle/actions/list-rooms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AskHandle `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/askhandle/actions/list-rooms/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/askhandle/actions/list-rooms/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "greetingMessage": "string",
      "isBotUse": true,
      "isConfirmedForm": true,
      "isSchedulingOnly": true,
      "label": "string",
      "messages": [
        [
          {}
        ]
      ],
      "name": "Ava Chen",
      "rating": 1,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp. |
| `greetingMessage` | string | Greeting message. |
| `isBotUse` | boolean | Whether bot usage is enabled. |
| `isConfirmedForm` | boolean | Whether confirmed-form mode is enabled. |
| `isSchedulingOnly` | boolean | Whether the room is scheduling-only. |
| `label` | string | Room label. |
| `messages[]` | array<object> | Room message list. |
| `name` | string | Room name. |
| `rating` | number | Room rating. |
| `uuid` | string | Room UUID. |

## Native endpoint

Through the native AskHandle API, this operation is `GET /rooms/` (base URL `https://dashboard.askhandle.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rooms.md) for the provider-specific parameters and requirements.

