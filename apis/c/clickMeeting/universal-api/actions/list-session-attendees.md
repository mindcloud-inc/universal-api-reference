# ClickMeeting: List Session Attendees

Retrieves attendees for a session in ClickMeeting.

```
POST https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-session-attendees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickMeeting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-session-attendees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "room_id": 1,
    "session_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-session-attendees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "room_id": 1,
      "session_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `room_id` | number | yes | Conference room identifier. |
| `session_id` | number | yes | Session identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "device": "string",
      "email": "ava@example.com",
      "nickname": "Ava Chen",
      "polls": [
        {}
      ],
      "rating": "string",
      "rating_comment": "string",
      "role": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `device` | string | Attendee device/user agent. |
| `email` | string | Attendee email address. |
| `nickname` | string | Attendee nickname. |
| `polls` | array<object> | Poll results captured for the attendee. |
| `rating` | string | Attendee rating. |
| `rating_comment` | string | Attendee rating comment. |
| `role` | string | Attendee role. |
| `uid` | string | Attendee unique identifier. |

## Native endpoint

Through the native ClickMeeting API, this operation is `GET conferences/{{room_id}}/sessions/{{session_id}}/attendees` (base URL `https://api.clickmeeting.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-session-attendees.md) for the provider-specific parameters and requirements.

