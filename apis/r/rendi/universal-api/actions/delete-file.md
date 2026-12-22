# Rendi: Delete File

Deletes a stored file from Rendi.

```
POST https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rendi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "86bb48ca-9f6d-4eff-b5a1-e8b426f169ac"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "86bb48ca-9f6d-4eff-b5a1-e8b426f169ac"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | UUID of the stored file to delete. Example: `86bb48ca-9f6d-4eff-b5a1-e8b426f169ac`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rendi API returns.

## Native endpoint

Through the native Rendi API, this operation is `DELETE /v1/files/:file_id` (base URL `https://api.rendi.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-file.md) for the provider-specific parameters and requirements.

