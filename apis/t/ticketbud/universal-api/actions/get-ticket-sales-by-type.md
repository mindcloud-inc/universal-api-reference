# Ticketbud: Get Ticket Sales By Type

Retrieves ticket sales by ticket type from Ticketbud.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/get-ticket-sales-by-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketbud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/get-ticket-sales-by-type/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketbud/actions/get-ticket-sales-by-type/run', {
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
| `eventId` | string | yes | The Ticketbud event ID that owns the ticket type. |
| `id` | string | yes | The Ticketbud ticket type ID to retrieve sales for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "tickets": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object | Ticket-type sales summary metadata. |
| `tickets` | array<object> | Tickets sold for the selected ticket type. |

## Native endpoint

Through the native Ticketbud API, this operation is `GET /events/:eventId/ticket_sales/:id.json` (base URL `https://api.ticketbud.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket-sales-by-type.md) for the provider-specific parameters and requirements.

