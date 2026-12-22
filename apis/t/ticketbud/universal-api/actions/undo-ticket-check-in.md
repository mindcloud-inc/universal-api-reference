# Ticketbud: Undo Ticket Check In

Reverses a ticket check-in in Ticketbud.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/undo-ticket-check-in/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketbud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/undo-ticket-check-in/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/undo-ticket-check-in/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string",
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
| `eventId` | string | yes | The Ticketbud event ID that owns the ticket. |
| `id` | string | yes | The Ticketbud ticket ID to undo check-in for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "ticket": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object | Ticket check-in counters for the event. |
| `ticket` | object | The updated Ticketbud ticket after reversing check-in. |

## Native endpoint

Through the native Ticketbud API, this operation is `PUT /events/:eventId/tickets/:id/check_in.json` (base URL `https://api.ticketbud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/undo-ticket-check-in.md) for the provider-specific parameters and requirements.

