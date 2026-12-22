# AddEvent: Update event



```
POST https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/update-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AddEvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/update-event/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/update-event/run', {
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
| `title` | string | no |  |
| `calendarId` | string | no |  |
| `datetimeStart` | string | no |  |
| `datetimeEnd` | string | no |  |
| `allDayEvent` | boolean | no | Whether the event should be treated as an all-day event. |
| `timezone` | string | no |  |
| `recurringRule` | string | no |  |
| `description` | string | no |  |
| `internalName` | string | no |  |
| `location` | string | no |  |
| `locationId` | number | no |  |
| `organizerName` | string | no |  |
| `organizerEmail` | string | no |  |
| `reminder` | number | no | Minutes before start time to send a reminder. |
| `color` | number | no | Palette color value for the event. |
| `freeBusy` | string | no | Whether the event appears as free, busy, or uses the default. |
| `landingPageTemplateId` | string | no | Custom event landing page template ID or default. |
| `rsvpEnabled` | boolean | no | Whether attendees must RSVP before adding the event. |
| `rsvpFormId` | string | no | Custom RSVP form ID or default. |
| `customData` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allDayEvent": true,
      "calendarId": "string",
      "color": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "datetimeEnd": "2026-05-07T12:00:00.000Z",
      "datetimeStart": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "freeBusy": "string",
      "id": "string",
      "internalName": "Ava Chen",
      "landingPageTemplateId": "string",
      "linkLong": "https://example.com",
      "linkShort": "https://example.com",
      "location": "string",
      "locationId": 1,
      "modified": "2026-05-07T12:00:00.000Z",
      "organizerEmail": "ava@example.com",
      "organizerName": "Ava Chen",
      "recurringRule": "string",
      "reminder": 1,
      "rsvp": {
        "settings": {
          "inactive": true,
          "notifyEmails": "ava@example.com",
          "notifyFrequency": "string",
          "rsvpFormId": "string",
          "rsvpInactiveBefore": 1,
          "rsvpInactiveMessage": "string",
          "rsvpSeatsExceedMessage": "string",
          "seatsLimit": 1,
          "seatsLimited": true
        },
        "stats": {
          "countCantgo": 1,
          "countGoing": 1,
          "countMaybe": 1,
          "countTotal": 1,
          "seatsLeft": 1
        }
      },
      "rsvpEnabled": true,
      "timezone": "string",
      "title": "string",
      "uniqueKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allDayEvent` | boolean | Whether the event is all-day. |
| `calendarId` | string | Associated calendar ID. |
| `color` | number | Event color value. |
| `created` | date | Event creation timestamp. |
| `datetimeEnd` | date | Event end timestamp. |
| `datetimeStart` | date | Event start timestamp. |
| `description` | string | Event description. |
| `freeBusy` | string | Free/busy visibility setting. |
| `id` | string | Unique identifier for the event. |
| `internalName` | string | Internal-only event name. |
| `landingPageTemplateId` | string | Assigned event landing page template ID. |
| `linkLong` | string | Public long URL for the event. |
| `linkShort` | string | Public short URL for the event. |
| `location` | string | Event location. |
| `locationId` | number | Saved location ID. |
| `modified` | date | Event last modified timestamp. |
| `organizerEmail` | string | Organizer email. |
| `organizerName` | string | Organizer name. |
| `recurringRule` | string | Recurring rule in iCalendar format. |
| `reminder` | number | Reminder lead time in minutes. |
| `rsvp.settings.inactive` | boolean |  |
| `rsvp.settings.notifyEmails` | string |  |
| `rsvp.settings.notifyFrequency` | string |  |
| `rsvp.settings.rsvpFormId` | string |  |
| `rsvp.settings.rsvpInactiveBefore` | number |  |
| `rsvp.settings.rsvpInactiveMessage` | string |  |
| `rsvp.settings.rsvpSeatsExceedMessage` | string |  |
| `rsvp.settings.seatsLimit` | number |  |
| `rsvp.settings.seatsLimited` | boolean |  |
| `rsvp.stats.countCantgo` | number |  |
| `rsvp.stats.countGoing` | number |  |
| `rsvp.stats.countMaybe` | number |  |
| `rsvp.stats.countTotal` | number |  |
| `rsvp.stats.seatsLeft` | number |  |
| `rsvpEnabled` | boolean | Whether the event requires RSVP. |
| `timezone` | string | Event timezone. |
| `title` | string | Event title. |
| `uniqueKey` | string | Public identifier for the event. |

## Native endpoint

Through the native AddEvent API, this operation is `PATCH /events/:event_id` (base URL `https://api.addevent.com/calevent/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-event.md) for the provider-specific parameters and requirements.

