# Usedesk: Create Ticket

Creates a new ticket in Usedesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/create-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Usedesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/create-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subject": "string",
    "message": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/create-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subject": "string",
      "message": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientEmail` | string | no | Client email when creating or attaching the ticket. |
| `clientName` | string | no | Client name when creating or attaching the ticket. |
| `priority` | string | no | Ticket priority: low, medium, urgent, or extreme. |
| `subject` | string | yes | Ticket subject. |
| `type` | string | no | Ticket type: question, task, problem, or incident. |
| `message` | string | yes | First ticket message. Supports HTML markup. |
| `clientId` | number | no | Client ID or the string new_client. |
| `channelId` | number | no | Channel ID in which the ticket will be created. |
| `status` | number | no | Ticket status ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": "string",
      "ticket_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | string |  |
| `ticket_id` | number |  |

## Native endpoint

Through the native Usedesk API, this operation is `POST /create/ticket` (base URL `https://secure.usedesk.com/uapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-ticket.md) for the provider-specific parameters and requirements.

