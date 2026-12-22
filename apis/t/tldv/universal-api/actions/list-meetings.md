# tl:dv: List Meetings

Retrieves meetings from tl:dv.

```
POST https://connect.mindcloud.co/v2/universal/apps/tldv/actions/list-meetings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a tl:dv `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tldv/actions/list-meetings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tldv/actions/list-meetings/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Search meetings by keyword. |
| `from` | date | no | Return meetings from this date forward. |
| `to` | date | no | Return meetings up to this date. |
| `onlyParticipated` | boolean | no | Only include meetings the authenticated user participated in. |
| `meetingType` | string | no | Filter meetings by type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": 1,
      "extraProperties": {},
      "happenedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "invitees": [
        {}
      ],
      "name": "Ava Chen",
      "organizer": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | number | The meeting duration in seconds. |
| `extraProperties` | object | Additional meeting metadata such as conferenceId. |
| `happenedAt` | date | When the meeting happened. |
| `id` | string | The tl;dv meeting identifier. |
| `invitees` | array<object> | The meeting invitees. |
| `name` | string | The meeting name. |
| `organizer` | object | The meeting organizer. |
| `url` | string | The meeting URL. |

## Native endpoint

Through the native tl:dv API, this operation is `GET /v1alpha1/meetings` (base URL `https://pasta.tldv.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-meetings.md) for the provider-specific parameters and requirements.

