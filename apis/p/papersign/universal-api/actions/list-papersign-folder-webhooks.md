# Papersign: List Papersign Folder Webhooks



```
POST https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-folder-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Papersign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-folder-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-folder-webhooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | string | yes | The Papersign folder ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": {
        "webhooks": {
          "folder": {
            "id": 1,
            "name": "Ava Chen"
          },
          "id": 1,
          "scope": "string",
          "target_url": "https://example.com",
          "triggers": [
            "string"
          ]
        }
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results.webhooks.folder.id` | number | The unique identifier of the folder. |
| `results.webhooks.folder.name` | string | The name of the folder. |
| `results.webhooks.id` | number | The unique identifier of the webhook. |
| `results.webhooks.scope` | string | The scope of the webhook. |
| `results.webhooks.target_url` | string | The target URL for the webhook. |
| `results.webhooks.triggers[]` | string | The webhook triggers. |
| `status` | string | Response status. |

## Native endpoint

Through the native Papersign API, this operation is `GET /papersign/folders/:id/webhooks` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-papersign-folder-webhooks.md) for the provider-specific parameters and requirements.

