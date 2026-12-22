# Rendi: Delete Files in Bulk

Deletes multiple stored files from Rendi.

```
POST https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-files-in-bulk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rendi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-files-in-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileIds": "987fcdeb-a89b-43d3-b456-789012345678"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-files-in-bulk/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileIds": "987fcdeb-a89b-43d3-b456-789012345678"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileIds` | object<string> | yes | Array of file UUIDs to delete (1-1000 items). Example: `987fcdeb-a89b-43d3-b456-789012345678`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted_file_ids": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted_file_ids` | array<string> | List of file UUIDs that were successfully deleted |

## Native endpoint

Through the native Rendi API, this operation is `POST /v1/files/bulk-delete` (base URL `https://api.rendi.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-files-in-bulk.md) for the provider-specific parameters and requirements.

