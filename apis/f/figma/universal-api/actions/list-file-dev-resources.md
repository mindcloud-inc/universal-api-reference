# Figma: List File Dev Resources

Retrieves dev resources from a Figma file.

```
POST https://connect.mindcloud.co/v2/universal/apps/figma/actions/list-file-dev-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Figma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/figma/actions/list-file-dev-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/figma/actions/list-file-dev-resources/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file_key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file_key` | string | yes | Main Figma file key (not a branch key). |
| `node_ids` | string | no | Comma-separated node IDs to scope returned dev resources. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fileKey": "string",
      "id": "string",
      "name": "Ava Chen",
      "nodeId": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fileKey` | string |  |
| `id` | string |  |
| `name` | string |  |
| `nodeId` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Figma API, this operation is `GET https://api.figma.com/v1/files/:file_key/dev_resources` (base URL `https://api.figma.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-file-dev-resources.md) for the provider-specific parameters and requirements.

