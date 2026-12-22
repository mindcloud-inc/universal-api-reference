# SigParser: List Meetings By Attendee Email



```
POST https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-meetings-by-attendee-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigParser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-meetings-by-attendee-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/list-meetings-by-attendee-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emailAddress` | string | yes | Attendee email address to filter by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendees": [
        {}
      ],
      "cancelled": "string",
      "end": "string",
      "icaluid": "string",
      "icaluidDistinct": "string",
      "instanceType": "string",
      "lastmodified": 1,
      "location": "string",
      "mailboxInstance": {},
      "occurrences": [
        "string"
      ],
      "organizer": "string",
      "organizerName": "Ava Chen",
      "recurring": true,
      "sensitivity": "string",
      "showAs": "string",
      "start": "string",
      "subject": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendees` | array<object> | Meeting attendees. |
| `cancelled` | string | Cancellation timestamp, when present. |
| `end` | string | Meeting end time. |
| `icaluid` | string | Meeting iCal UID. |
| `icaluidDistinct` | string | Distinct iCal UID for occurrences or exceptions. |
| `instanceType` | string | Meeting instance type. |
| `lastmodified` | number | Watermark for incremental meeting syncs. |
| `location` | string | Meeting location. |
| `mailboxInstance` | object | Mailbox instance metadata. |
| `occurrences` | array<string> | Occurrence timestamps for series masters. |
| `organizer` | string | Organizer email address. |
| `organizerName` | string | Organizer display name. |
| `recurring` | boolean | Whether the meeting is recurring. |
| `sensitivity` | string | Meeting sensitivity level. |
| `showAs` | string | Availability status for the meeting. |
| `start` | string | Meeting start time. |
| `subject` | string | Meeting subject. |

## Native endpoint

Through the native SigParser API, this operation is `GET /api/Meetings/Distinct` (base URL `https://ipaas.sigparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-meetings-by-attendee-email.md) for the provider-specific parameters and requirements.

