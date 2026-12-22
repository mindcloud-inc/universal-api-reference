# Invoice Ninja: Show Quote



```
POST https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/show-quote/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invoice Ninja `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/show-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "quoteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/show-quote/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "quoteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `quoteId` | string | yes | Hashed quote ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "archived_at": 1,
      "balance": 1,
      "client_id": "string",
      "created_at": 1,
      "date": "string",
      "documents": [
        {}
      ],
      "due_date": "string",
      "entity_type": "string",
      "id": "string",
      "invitations": [
        {}
      ],
      "is_deleted": true,
      "line_items": [
        {}
      ],
      "number": "string",
      "public_notes": "string",
      "status_id": "string",
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `archived_at` | number |  |
| `balance` | number |  |
| `client_id` | string |  |
| `created_at` | number |  |
| `date` | string |  |
| `documents` | array<object> |  |
| `due_date` | string |  |
| `entity_type` | string |  |
| `id` | string |  |
| `invitations` | array<object> |  |
| `is_deleted` | boolean |  |
| `line_items` | array<object> |  |
| `number` | string |  |
| `public_notes` | string |  |
| `status_id` | string |  |
| `updated_at` | number |  |

## Native endpoint

Through the native Invoice Ninja API, this operation is `GET /quotes/:id` (base URL `https://invoicing.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-quote.md) for the provider-specific parameters and requirements.

