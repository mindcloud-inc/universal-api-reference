# AddEvent: Create RSVP attendee



```
POST https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/create-rsvp-attendee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AddEvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/create-rsvp-attendee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/create-rsvp-attendee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | Unique identifier for the event. |
| `email` | string | no | Email address for the RSVP attendee. |
| `attending` | string | no | RSVP response status. Default: `going`. |
| `notify` | string | no | Optional. Leave blank unless you want AddEvent notification emails; when used, set this to active. |
| `rsvpFormData` | object | no | For the default RSVP form, include `{ "name": "Attendee Name" }`. Custom RSVP forms may require additional keys. |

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

Through the native AddEvent API, this operation is `POST /events/:event_id/rsvps` (base URL `https://api.addevent.com/calevent/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-rsvp-attendee.md) for the provider-specific parameters and requirements.

