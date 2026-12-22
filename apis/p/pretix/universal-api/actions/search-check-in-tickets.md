# pretix: Search Check In Tickets

Searches check-in tickets in pretix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/search-check-in-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/search-check-in-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizer": "string",
    "list": "string",
    "search": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/search-check-in-tickets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizer": "string",
      "list": "string",
      "search": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizer` | string | yes | pretix organizer slug. |
| `list` | string | yes | Check-in list ID to search within. |
| `search` | string | yes | Ticket, attendee, or order search text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answers": [
        {}
      ],
      "attendeeEmail": "ava@example.com",
      "attendeeName": "Ava Chen",
      "checkins": [
        {}
      ],
      "id": 1,
      "item": 1,
      "order": "string",
      "positionid": 1,
      "price": "string",
      "variation": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answers[]` | object |  |
| `attendeeEmail` | string |  |
| `attendeeName` | string |  |
| `checkins[]` | object |  |
| `id` | number |  |
| `item` | number |  |
| `order` | string |  |
| `positionid` | number |  |
| `price` | string |  |
| `variation` | number |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/checkinrpc/search/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-check-in-tickets.md) for the provider-specific parameters and requirements.

