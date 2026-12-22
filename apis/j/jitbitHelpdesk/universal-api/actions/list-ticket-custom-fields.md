# Jitbit Helpdesk: List Ticket Custom Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-ticket-custom-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-ticket-custom-fields/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-ticket-custom-fields/run', {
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
| `id` | number | yes | Jitbit ticket ID to list custom fields for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fieldId": 1,
      "id": 1,
      "label": "string",
      "name": "Ava Chen",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldId` | number | Ticket custom field ID when present. |
| `id` | number | Field identifier when present. |
| `label` | string | Field label. |
| `name` | string | Field name. |
| `value` | string | Current custom field value. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /TicketCustomFields` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ticket-custom-fields.md) for the provider-specific parameters and requirements.

