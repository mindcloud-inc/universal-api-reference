# Toofr: Get Email List Record

Retrieves an email list record from Toofr.

```
POST https://connect.mindcloud.co/v2/universal/apps/toofr/actions/get-email-list-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toofr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toofr/actions/get-email-list-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toofr/actions/get-email-list-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Email list record ID. |
| `listId` | string | yes | Email list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "email_address": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "last_name": "Chen",
      "processed_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string |  |
| `created_at` | date |  |
| `email_address` | string |  |
| `first_name` | string |  |
| `id` | string |  |
| `last_name` | string |  |
| `processed_at` | date |  |

## Native endpoint

Through the native Toofr API, this operation is `GET /lists/:list_id/list_records/:id` (base URL `https://www.findemails.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-list-record.md) for the provider-specific parameters and requirements.

