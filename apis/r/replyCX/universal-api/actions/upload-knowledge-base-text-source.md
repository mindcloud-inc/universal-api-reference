# ReplyCX: Upload Knowledge Base Text Source



```
POST https://connect.mindcloud.co/v2/universal/apps/replyCX/actions/upload-knowledge-base-text-source/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ReplyCX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/replyCX/actions/upload-knowledge-base-text-source/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgeBaseId": 1,
    "q1": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/replyCX/actions/upload-knowledge-base-text-source/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgeBaseId": 1,
      "q1": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeBaseId` | number | yes |  |
| `q1` | string | yes | Text content to upload as one knowledge-base source field. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ReplyCX API returns.

## Native endpoint

Through the native ReplyCX API, this operation is `POST /api/v1/ai/knowledge-base/:knowledge_base_id/upload/sources` (base URL `https://api.reply.cx`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-knowledge-base-text-source.md) for the provider-specific parameters and requirements.

