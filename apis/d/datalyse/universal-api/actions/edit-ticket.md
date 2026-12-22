# Datalyse: Edit Ticket

Updates an existing ticket in Datalyse.

```
POST https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/edit-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datalyse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/edit-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datalyse/actions/edit-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | no | Agent ID or "unassigned" (optional) |
| `pipeline` | string | no | Pipeline ID (optional) |
| `status` | string | no | Status ID (optional) |
| `ticketDescription` | string | no | Description for the ticket (optional) |
| `ticketId` | string | yes | ID of the ticket to edit |
| `ticketName` | string | no | Name for the ticket (optional) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string | API response status |

## Native endpoint

Through the native Datalyse API, this operation is `POST /api/1.0/tickets/edit.json` (base URL `https://api.datalyse.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-ticket.md) for the provider-specific parameters and requirements.

