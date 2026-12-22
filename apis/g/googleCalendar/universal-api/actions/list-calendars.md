# Google Calendar: List Calendars

Retrieves calendar list entries from Google Calendar.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleCalendar/actions/list-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Calendar `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleCalendar/actions/list-calendars/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleCalendar/actions/list-calendars/run', {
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
| `accessRole` | list | no |  |
| `showHidden` | boolean | no |  |
| `showDeleted` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessRole": "string",
      "backgroundColor": "string",
      "colorId": "string",
      "conferenceProperties": {
        "allowedConferenceSolutionTypes": [
          "string"
        ]
      },
      "defaultReminders": [
        {
          "method": "string",
          "minutes": 1
        }
      ],
      "etag": "string",
      "foregroundColor": "string",
      "id": "string",
      "kind": "string",
      "notificationSettings": {
        "notifications": [
          {
            "method": "string",
            "type": "string"
          }
        ]
      },
      "primary": true,
      "selected": true,
      "summary": "string",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessRole` | string |  |
| `backgroundColor` | string |  |
| `colorId` | string |  |
| `conferenceProperties.allowedConferenceSolutionTypes[]` | string |  |
| `defaultReminders[].method` | string |  |
| `defaultReminders[].minutes` | number |  |
| `etag` | string |  |
| `foregroundColor` | string |  |
| `id` | string |  |
| `kind` | string |  |
| `notificationSettings.notifications[].method` | string |  |
| `notificationSettings.notifications[].type` | string |  |
| `primary` | boolean |  |
| `selected` | boolean |  |
| `summary` | string |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Google Calendar API, this operation is `GET users/me/calendarList` (base URL `https://www.googleapis.com/calendar/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-calendars.md) for the provider-specific parameters and requirements.

