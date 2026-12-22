# Mona AI: Get Knowledge Structure

Retrieves the knowledge structure from Mona AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-knowledge-structure/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mona AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-knowledge-structure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "permission": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monaAI/actions/get-knowledge-structure/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "permission": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeItemCounts` | boolean | no | Whether to include item counts in the knowledge structure. |
| `maxDepth` | number | no | Maximum folder depth to return. |
| `permission` | string | yes | Mona permission string required by the knowledge structure endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "structure": [
          {}
        ]
      },
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Knowledge structure result container. |
| `data.structure` | array<object> | Knowledge structure entries. |
| `message` | string | Knowledge structure retrieval status message. |
| `success` | boolean | Whether Mona retrieved the knowledge structure. |

## Native endpoint

Through the native Mona AI API, this operation is `POST /companyKnowledge/getKnowledgeStructure` (base URL `https://api.mona-ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-knowledge-structure.md) for the provider-specific parameters and requirements.

