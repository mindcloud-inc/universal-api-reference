# MailoPost: Get Recipient

Retrieves a recipient from a MailoPost list.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/get-recipient/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailoPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/get-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailoPost/actions/get-recipient/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | MailoPost recipient list identifier. |
| `id` | string | yes | MailoPost recipient identifier. |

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

Through the native MailoPost API, this operation is `GET /email/lists/:list_id/recipients/:id` (base URL `https://api.mailopost.ru/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recipient.md) for the provider-specific parameters and requirements.

