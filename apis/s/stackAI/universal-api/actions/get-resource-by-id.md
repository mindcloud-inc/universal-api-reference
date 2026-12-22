# Stack AI: Get Resource by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-resource-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stack AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-resource-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeBaseId": "string",
    "resourceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-resource-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeBaseId": "string",
      "resourceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeBaseId` | string | yes | The knowledge base identifier. |
| `resourceId` | string | yes | The resource identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content_hash": "string",
      "content_mime": "string",
      "created_at": "string",
      "dataloader_metadata": {},
      "indexed_at": "string",
      "knowledge_base_id": "string",
      "modified_at": "string",
      "resource_id": "string",
      "resource_path": "string",
      "size": 1,
      "status": "string",
      "user_metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content_hash` | string | Content hash for the resource body. |
| `content_mime` | string | Detected MIME type for the resource. |
| `created_at` | string | When the resource was created. |
| `dataloader_metadata` | object | Loader metadata attached to the resource. |
| `indexed_at` | string | When Stack AI indexed the resource, when present. |
| `knowledge_base_id` | string | The knowledge base identifier for the resource. |
| `modified_at` | string | When the resource was last modified. |
| `resource_id` | string | The resource identifier. |
| `resource_path` | string | The resource path or filename. |
| `size` | number | Resource size in bytes. |
| `status` | string | Current Stack AI resource processing status. |
| `user_metadata` | object | User metadata attached to the resource. |

## Native endpoint

Through the native Stack AI API, this operation is `GET /v1/knowledge-bases/:knowledge_base_id/resources/:resource_id` (base URL `https://api.stack-ai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-resource-by-id.md) for the provider-specific parameters and requirements.

