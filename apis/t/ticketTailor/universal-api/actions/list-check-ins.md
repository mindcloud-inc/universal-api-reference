# Ticket Tailor: List Check Ins

Retrieves box office check-ins from Ticket Tailor.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/list-check-ins/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticket Tailor `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/list-check-ins/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/list-check-ins/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "checkInAt": 1,
      "createdAt": 1,
      "eventId": "string",
      "id": "string",
      "issuedTicketId": "string",
      "localUniqueId": "string",
      "object": "string",
      "quantity": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkInAt` | number | Timestamp of when the ticket is checked in or out |
| `createdAt` | number | Check in creation timestamp |
| `eventId` | string | The ID of the associated event |
| `id` | string |  |
| `issuedTicketId` | string | The ID of the associated ticket that is to be checked in or out |
| `localUniqueId` | string | The optional unique ID that safegards from accidentally checking in multiple times |
| `object` | string |  |
| `quantity` | number | in=1, out=-1 |

## Native endpoint

Through the native Ticket Tailor API, this operation is `GET /v1/check_ins` (base URL `https://api.tickettailor.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-check-ins.md) for the provider-specific parameters and requirements.

