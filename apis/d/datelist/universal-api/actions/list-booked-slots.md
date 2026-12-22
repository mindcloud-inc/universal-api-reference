# Datelist: List Booked Slots

Retrieves booked slots from Datelist by email, calendar, or date.

```
POST https://connect.mindcloud.co/v2/universal/apps/datelist/actions/list-booked-slots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datelist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datelist/actions/list-booked-slots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datelist/actions/list-booked-slots/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | no | Only return booked slots matching a specific email. |
| `calendarId` | number | no | Only return booked slots for a specific calendar. |
| `from` | string | no | Only return booked slots starting from this ISO 8601 date-time. |
| `to` | string | no | Only return booked slots up to this ISO 8601 date-time. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "calendarId": 1,
      "createdAt": "string",
      "createdFrom": "string",
      "customFieldValues": {},
      "deletedAt": "string",
      "email": "ava@example.com",
      "emailNotificationReallySentAt": "ava@example.com",
      "emailNotificationSentAt": "ava@example.com",
      "end": "string",
      "externalId": "string",
      "firstName": "Ava",
      "id": 1,
      "integrationDetails": {},
      "language": "string",
      "lastName": "Chen",
      "phone": "string",
      "phoneNotificationReallySentAt": "string",
      "phoneNotificationSentAt": "string",
      "productId": 1,
      "start": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendarId` | number | Calendar ID. |
| `createdAt` | string | Creation timestamp. |
| `createdFrom` | string | Source that created the booking. |
| `customFieldValues` | object | Custom field values. |
| `deletedAt` | string | Deletion timestamp, when present. |
| `email` | string | Customer email. |
| `emailNotificationReallySentAt` | string | Confirmed email send timestamp. |
| `emailNotificationSentAt` | string | Email notification sent timestamp. |
| `end` | string | End timestamp. |
| `externalId` | string | External identifier. |
| `firstName` | string | Customer first name. |
| `id` | number | Booked slot ID. |
| `integrationDetails` | object | Integration details. |
| `language` | string | Preferred language. |
| `lastName` | string | Customer last name. |
| `phone` | string | Customer phone. |
| `phoneNotificationReallySentAt` | string | Confirmed phone send timestamp. |
| `phoneNotificationSentAt` | string | Phone notification sent timestamp. |
| `productId` | number | Product ID. |
| `start` | string | Start timestamp. |
| `updatedAt` | string | Update timestamp. |

## Native endpoint

Through the native Datelist API, this operation is `GET /booked_slots` (base URL `https://datelist.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-booked-slots.md) for the provider-specific parameters and requirements.

