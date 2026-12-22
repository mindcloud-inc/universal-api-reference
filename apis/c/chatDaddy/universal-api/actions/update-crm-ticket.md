# ChatDaddy: Update CRM Ticket

Updates an existing CRM ticket in ChatDaddy.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatDaddy/actions/update-crm-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatDaddy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatDaddy/actions/update-crm-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "sample-ticket-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatDaddy/actions/update-crm-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "sample-ticket-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | CRM ticket identifier to update. Default: `sample-ticket-id`. |
| `title` | string | no | Updated CRM ticket title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "updated": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the CRM ticket update completed successfully. |
| `updated` | number | How many CRM tickets were updated. |

## Native endpoint

Through the native ChatDaddy API, this operation is `PATCH /crm/tickets/{id}` (base URL `https://api.chatdaddy.tech/im`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-crm-ticket.md) for the provider-specific parameters and requirements.

