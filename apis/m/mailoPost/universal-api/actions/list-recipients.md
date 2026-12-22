# MailoPost: List Recipients

Retrieves recipients from a MailoPost list.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/list-recipients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailoPost `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/list-recipients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/list-recipients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | MailoPost recipient list identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confirmed": true,
      "email": "ava@example.com",
      "id": 1,
      "list_id": 1,
      "status": "string",
      "tags": [
        "string"
      ],
      "values": [
        {
          "kind": "string",
          "parameter_id": 1,
          "value": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confirmed` | boolean |  |
| `email` | string |  |
| `id` | number |  |
| `list_id` | number |  |
| `status` | string |  |
| `tags[]` | string |  |
| `values[].kind` | string |  |
| `values[].parameter_id` | number |  |
| `values[].value` | string |  |

## Native endpoint

Through the native MailoPost API, this operation is `GET /email/lists/:id/recipients` (base URL `https://api.mailopost.ru/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-recipients.md) for the provider-specific parameters and requirements.

