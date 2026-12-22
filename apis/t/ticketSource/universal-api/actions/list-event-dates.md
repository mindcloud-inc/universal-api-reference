# TicketSource: List Event Dates

Retrieves dates for an event from TicketSource.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketSource/actions/list-event-dates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TicketSource `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketSource/actions/list-event-dates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketSource/actions/list-event-dates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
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
| `eventId` | string | yes | The unique identifier for an Event record |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "cancelled": true,
        "createdAt": "2026-05-07T12:00:00.000Z",
        "doorsOpen": "string",
        "end": "string",
        "onSale": true,
        "onSaleEnd": "string",
        "onSaleStart": "string",
        "public": true,
        "start": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      },
      "id": "string",
      "links": {
        "bookings": "https://example.com",
        "bookNow": "https://example.com",
        "event": "https://example.com",
        "self": "https://example.com",
        "venue": "https://example.com"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.cancelled` | boolean |  |
| `attributes.createdAt` | date |  |
| `attributes.doorsOpen` | string |  |
| `attributes.end` | string |  |
| `attributes.onSale` | boolean |  |
| `attributes.onSaleEnd` | string |  |
| `attributes.onSaleStart` | string |  |
| `attributes.public` | boolean |  |
| `attributes.start` | string |  |
| `attributes.updatedAt` | date |  |
| `id` | string |  |
| `links.bookings` | string |  |
| `links.bookNow` | string |  |
| `links.event` | string |  |
| `links.self` | string |  |
| `links.venue` | string |  |
| `type` | string |  |

## Native endpoint

Through the native TicketSource API, this operation is `GET /events/{EventId}/dates` (base URL `https://api.ticketsource.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-event-dates.md) for the provider-specific parameters and requirements.

