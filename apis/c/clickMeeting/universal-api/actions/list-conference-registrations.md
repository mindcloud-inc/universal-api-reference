# ClickMeeting: List Conference Registrations

Retrieves conference registrations from ClickMeeting by registration status.

```
POST https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-conference-registrations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickMeeting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-conference-registrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "room_id": 1,
    "status": "all"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-conference-registrations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "room_id": 1,
      "status": "all"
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
| `status` | list | yes | Filter registrations by status. One of: `active`, `all`. Default: `all`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "fields": {},
      "id": 1,
      "registration_confirmed": "string",
      "registration_date": "2026-05-07T12:00:00.000Z",
      "session_id": 1,
      "visitor_nickname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Registrant email address. |
| `fields` | object | Registration field values. |
| `id` | number | Registration identifier. |
| `registration_confirmed` | string | Registration confirmation state. |
| `registration_date` | date | Registration timestamp. |
| `session_id` | number | Session identifier. |
| `visitor_nickname` | string | Registrant nickname. |

## Native endpoint

Through the native ClickMeeting API, this operation is `GET conferences/{{room_id}}/registrations/{{status}}` (base URL `https://api.clickmeeting.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conference-registrations.md) for the provider-specific parameters and requirements.

