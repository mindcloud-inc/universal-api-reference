# SupportBee: Add Label to Ticket

Adds a label to a SupportBee ticket.

```
POST https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/add-label-to-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SupportBee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/add-label-to-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": 1,
    "labelName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supportBee/actions/add-label-to-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": 1,
      "labelName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ticketId` | number | yes | SupportBee ticket ID. |
| `labelName` | string | yes | Label name to attach to the ticket. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": {
        "id": 1,
        "label": "string",
        "ticket": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | object |  |
| `label.id` | number |  |
| `label.label` | string |  |
| `label.ticket` | number |  |

## Native endpoint

Through the native SupportBee API, this operation is `POST /tickets/:ticket_id/labels/:label_name` (base URL `https://{{credentials.company}}.supportbee.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-label-to-ticket.md) for the provider-specific parameters and requirements.

