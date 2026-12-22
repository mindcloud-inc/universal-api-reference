# Usedesk: Get Ticket

Retrieves a ticket by ID from Usedesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/get-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Usedesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/get-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/usedesk/actions/get-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ticketId` | number | yes | Ticket ID. |
| `accessibleForAgentId` | number | no | Agent ID used to evaluate access rights for the ticket. |
| `properties[]` | array<string> | no | Additional ticket properties to include, such as SLA values. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changes": [
        {}
      ],
      "comments": [
        {}
      ],
      "custom_fields": [
        {}
      ],
      "tags": [
        {}
      ],
      "ticket": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changes` | array<object> |  |
| `comments` | array<object> |  |
| `custom_fields` | array<object> |  |
| `tags` | array<object> |  |
| `ticket` | object |  |

## Native endpoint

Through the native Usedesk API, this operation is `POST /ticket` (base URL `https://secure.usedesk.com/uapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket.md) for the provider-specific parameters and requirements.

