# Jitbit Helpdesk: List Linked Tickets



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-linked-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-linked-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-linked-tickets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Jitbit ticket ID to list linked tickets for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "firstName": "Ava",
      "issueDate": "string",
      "lastName": "Chen",
      "statusId": 1,
      "subject": "ava@example.com",
      "ticketId": 1,
      "userId": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `firstName` | string | Requester first name. |
| `issueDate` | string | Linked ticket creation timestamp. |
| `lastName` | string | Requester last name. |
| `statusId` | number | Linked ticket status ID. |
| `subject` | string | Linked ticket subject. |
| `ticketId` | number | Linked ticket ID. |
| `userId` | number | Requester user ID. |
| `username` | string | Requester username. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /LinkedTickets` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-linked-tickets.md) for the provider-specific parameters and requirements.

