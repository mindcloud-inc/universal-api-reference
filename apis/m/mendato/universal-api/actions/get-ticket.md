# Mendato: Get Ticket



```
POST https://connect.mindcloud.co/v2/universal/apps/mendato/actions/get-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendato/actions/get-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendato/actions/get-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | yes | GraphQL variables object for the Mendato ticket query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ticket": {
        "completedAt": "2026-05-07T12:00:00.000Z",
        "createdAt": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "dueDate": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "inputChannel": "string",
        "isPublic": true,
        "location": "string",
        "number": 1,
        "priority": "string",
        "rejectedAt": "2026-05-07T12:00:00.000Z",
        "status": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ticket.completedAt` | date |  |
| `ticket.createdAt` | date |  |
| `ticket.description` | string |  |
| `ticket.dueDate` | date |  |
| `ticket.id` | string |  |
| `ticket.inputChannel` | string |  |
| `ticket.isPublic` | boolean |  |
| `ticket.location` | string |  |
| `ticket.number` | number |  |
| `ticket.priority` | string |  |
| `ticket.rejectedAt` | date |  |
| `ticket.status` | string |  |
| `ticket.type` | string |  |

## Native endpoint

Through the native Mendato API, this operation is `POST /graphql` (base URL `https://api.mendato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket.md) for the provider-specific parameters and requirements.

