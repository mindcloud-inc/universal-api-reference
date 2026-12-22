# Calendly: List Scheduled Events

Retrieves scheduled events from Calendly.

```
POST https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-scheduled-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calendly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-scheduled-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organization": "https://api.calendly.com/organizations/e684df12-9454-43ef-8fc4-2d0faa4ec21e"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-scheduled-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organization": "https://api.calendly.com/organizations/e684df12-9454-43ef-8fc4-2d0faa4ec21e"
    },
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
| `organization` | list | yes | Organization URI filter. One of: `https://api.calendly.com/organizations/e684df12-9454-43ef-8fc4-2d0faa4ec21e`. Default: `https://api.calendly.com/organizations/e684df12-9454-43ef-8fc4-2d0faa4ec21e`. |
| `user` | list | no | User URI filter. One of: `https://api.calendly.com/users/264e5a40-147f-45f9-a96c-a6f2f0a91dff`. |
| `inviteeEmail` | string | no | Filter scheduled events by invitee email. |
| `status` | list | no | Event status filter. One of: `active`, `canceled`. |
| `group` | string | no | Group URI filter. |
| `sort` | list | no | Sort order for scheduled events. One of: `start_time:asc`, `start_time:desc`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `minStartTime` | date | no | Minimum event start timestamp (ISO-8601). Default: `2026-02-26T00:00:00Z`. |
| `maxStartTime` | date | no | Maximum event start timestamp (ISO-8601). Default: `2026-03-05T00:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calendarEvent": {},
      "cancellation": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "endTime": "2026-05-07T12:00:00.000Z",
      "eventGuests": [
        {}
      ],
      "eventMemberships": [
        {}
      ],
      "eventType": "string",
      "inviteesCounter": {},
      "location": {},
      "meetingNotesHtml": "string",
      "meetingNotesPlain": "string",
      "name": "Ava Chen",
      "startTime": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendarEvent` | object | Linked calendar event details. |
| `cancellation` | object | Cancellation details for canceled events. |
| `createdAt` | date | Event creation timestamp. |
| `endTime` | date | Event end timestamp. |
| `eventGuests` | array<object> | Guests on the scheduled event. |
| `eventMemberships` | array<object> | Event membership records for the scheduled event. |
| `eventType` | string | Event type URI for the scheduled event. |
| `inviteesCounter` | object | Invitee counter details for the scheduled event. |
| `location` | object | Event location details. |
| `meetingNotesHtml` | string | Meeting notes in HTML format. |
| `meetingNotesPlain` | string | Meeting notes in plain text format. |
| `name` | string | Scheduled event name. |
| `startTime` | date | Event start timestamp. |
| `status` | string | Scheduled event status. |
| `updatedAt` | date | Event last update timestamp. |
| `uri` | string | Scheduled event URI. |

## Native endpoint

Through the native Calendly API, this operation is `GET /scheduled_events` (base URL `https://api.calendly.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-scheduled-events.md) for the provider-specific parameters and requirements.

