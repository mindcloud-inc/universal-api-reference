# OnceHub: Get Booking



```
POST https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/get-booking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnceHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/get-booking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onceHub/actions/get-booking/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The OnceHub booking identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendees": [
        "string"
      ],
      "bookingCalendar": "string",
      "bookingPage": {},
      "cancelRescheduleInformation": {
        "actionedBy": "string",
        "reason": "string",
        "userId": "string"
      },
      "cancelUrl": "https://example.com",
      "contact": "string",
      "conversation": "string",
      "creationTime": "2026-05-07T12:00:00.000Z",
      "customerTimezone": "string",
      "durationMinutes": 1,
      "eventType": {},
      "externalCalendar": {
        "eventId": {},
        "id": {},
        "name": {},
        "type": "string"
      },
      "formSubmission": {},
      "icsUrl": "https://example.com",
      "id": "string",
      "inTrash": true,
      "lastUpdatedTime": "2026-05-07T12:00:00.000Z",
      "locationDescription": {},
      "masterPage": {},
      "object": "string",
      "owner": "string",
      "paymentInformation": {},
      "rescheduledBookingId": {},
      "rescheduleUrl": "https://example.com",
      "startingTime": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "subject": "string",
      "trackingId": "string",
      "utmParams": {},
      "virtualConferencing": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendees[]` | string |  |
| `bookingCalendar` | string |  |
| `bookingPage` | object |  |
| `cancelRescheduleInformation.actionedBy` | string |  |
| `cancelRescheduleInformation.reason` | string |  |
| `cancelRescheduleInformation.userId` | string |  |
| `cancelUrl` | string |  |
| `contact` | string |  |
| `conversation` | string |  |
| `creationTime` | date |  |
| `customerTimezone` | string |  |
| `durationMinutes` | number |  |
| `eventType` | object |  |
| `externalCalendar.eventId` | object |  |
| `externalCalendar.id` | object |  |
| `externalCalendar.name` | object |  |
| `externalCalendar.type` | string |  |
| `formSubmission` | object |  |
| `icsUrl` | string |  |
| `id` | string |  |
| `inTrash` | boolean |  |
| `lastUpdatedTime` | date |  |
| `locationDescription` | object |  |
| `masterPage` | object |  |
| `object` | string |  |
| `owner` | string |  |
| `paymentInformation` | object |  |
| `rescheduledBookingId` | object |  |
| `rescheduleUrl` | string |  |
| `startingTime` | date |  |
| `status` | string |  |
| `subject` | string |  |
| `trackingId` | string |  |
| `utmParams` | object |  |
| `virtualConferencing` | object |  |

## Native endpoint

Through the native OnceHub API, this operation is `GET /v2/bookings/:id` (base URL `https://api.oncehub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-booking.md) for the provider-specific parameters and requirements.

