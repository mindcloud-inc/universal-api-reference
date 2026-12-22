# ClustDoc: List Uploads By Dossier Item



```
POST https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-uploads-by-dossier-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClustDoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-uploads-by-dossier-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dossier_item_id": "14568006"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-uploads-by-dossier-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dossier_item_id": "14568006"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dossier_item_id` | string | yes | Return uploads for a specific dossier item. Default: `14568006`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "dossier_id": 1,
      "dossier_item_id": 1,
      "id": 1,
      "mime_type": "string",
      "name": "Ava Chen",
      "size": 1,
      "updated_at": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `dossier_id` | number |  |
| `dossier_item_id` | number |  |
| `id` | number |  |
| `mime_type` | string |  |
| `name` | string |  |
| `size` | number |  |
| `updated_at` | string |  |
| `url` | string |  |

## Native endpoint

Through the native ClustDoc API, this operation is `GET /uploads` (base URL `https://api.clustdoc.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-uploads-by-dossier-item.md) for the provider-specific parameters and requirements.

