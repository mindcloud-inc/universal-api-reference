# Pencil Spaces: Get Audit History



```
POST https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/get-audit-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pencil Spaces `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/get-audit-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pencilSpaces/actions/get-audit-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | The audited document to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "change_type": "string",
      "created_at": "string",
      "created_by": {},
      "is_deleted": true,
      "logs": [
        {}
      ],
      "model": "string",
      "model_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `change_type` | string |  |
| `created_at` | string |  |
| `created_by` | object |  |
| `is_deleted` | boolean |  |
| `logs` | array<object> |  |
| `model` | string |  |
| `model_id` | string |  |

## Native endpoint

Through the native Pencil Spaces API, this operation is `GET /audit/:documentId` (base URL `https://apis.pencilapp.com/public/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-audit-history.md) for the provider-specific parameters and requirements.

