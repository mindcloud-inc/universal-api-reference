# Documint: Delete Template

Permanently deletes an existing template from Documint.

```
POST https://connect.mindcloud.co/v2/universal/apps/documint/actions/delete-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documint/actions/delete-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "69bac297724eda8b0297192e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documint/actions/delete-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "69bac297724eda8b0297192e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Documint template ID to delete. Example: `69bac297724eda8b0297192e`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": [
        "string"
      ],
      "components": {},
      "id": "string",
      "name": "Ava Chen",
      "options": {},
      "thumbnail": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assets` | array<string> |  |
| `components` | object |  |
| `id` | string |  |
| `name` | string |  |
| `options` | object |  |
| `thumbnail` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Documint API, this operation is `DELETE /templates/:id` (base URL `https://api.documint.me/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-template.md) for the provider-specific parameters and requirements.

