# Eventzilla: List Event Attendees

Retrieves attendees for an event from Eventzilla.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/list-event-attendees/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventzilla `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/list-event-attendees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventzilla/actions/list-event-attendees/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | number | yes | The Eventzilla event identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "barCode": "string",
      "buyerFirstName": "Ava",
      "buyerLastName": "Chen",
      "email": "ava@example.com",
      "eventDate": "2026-05-07T12:00:00.000Z",
      "eventId": 1,
      "firstName": "Ava",
      "id": 1,
      "isAttended": true,
      "lastName": "Chen",
      "paymentType": "string",
      "questions": [
        {}
      ],
      "refno": "string",
      "ticketType": "string",
      "transactionAmount": 1,
      "transactionDate": "2026-05-07T12:00:00.000Z",
      "transactionStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `barCode` | string |  |
| `buyerFirstName` | string |  |
| `buyerLastName` | string |  |
| `email` | string |  |
| `eventDate` | date |  |
| `eventId` | number |  |
| `firstName` | string |  |
| `id` | number |  |
| `isAttended` | boolean |  |
| `lastName` | string |  |
| `paymentType` | string |  |
| `questions` | array<object> |  |
| `refno` | string |  |
| `ticketType` | string |  |
| `transactionAmount` | number |  |
| `transactionDate` | date |  |
| `transactionStatus` | string |  |

## Native endpoint

Through the native Eventzilla API, this operation is `GET /events/:eventid/attendees` (base URL `https://www.eventzillaapi.net/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-attendees.md) for the provider-specific parameters and requirements.

