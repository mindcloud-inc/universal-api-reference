# AddEvent: Search RSVP attendees



```
POST https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/search-rsvp-attendees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AddEvent `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/search-rsvp-attendees/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/search-rsvp-attendees/run', {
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
| `calendarIds[]` | array<string> | no | Limit results to specific calendars. Accepts multiple values in one string, delimited by `,`. |
| `eventIds[]` | array<string> | no | Limit results to specific events. Accepts multiple values in one string, delimited by `,`. |
| `attending[]` | array<string> | no | Filter RSVP attendees by response status. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attending": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "eventId": "string",
      "geoLocation": {
        "city": "string",
        "country": "string",
        "ip": "string",
        "location": "string",
        "postal": "string",
        "region": "string"
      },
      "id": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "rsvpFormData": {
        "name": "Ava Chen"
      },
      "rsvpFormLabels": {
        "email": "ava@example.com",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attending` | string | Attendee RSVP response. |
| `created` | date | Attendee creation timestamp. |
| `email` | string | Attendee email address. |
| `eventId` | string | Associated event ID. |
| `geoLocation.city` | string |  |
| `geoLocation.country` | string |  |
| `geoLocation.ip` | string |  |
| `geoLocation.location` | string |  |
| `geoLocation.postal` | string |  |
| `geoLocation.region` | string |  |
| `id` | string | Unique identifier of the RSVP attendee. |
| `modified` | date | Attendee last modified timestamp. |
| `rsvpFormData.name` | string |  |
| `rsvpFormLabels.email` | string |  |
| `rsvpFormLabels.name` | string |  |

## Native endpoint

Through the native AddEvent API, this operation is `GET /rsvps` (base URL `https://api.addevent.com/calevent/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-rsvp-attendees.md) for the provider-specific parameters and requirements.

