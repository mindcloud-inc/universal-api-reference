# Relevance AI: Get Tool



```
POST https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-tool/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Relevance AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-tool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "toolId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/get-tool/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "toolId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `toolId` | string | yes | The Relevance AI tool id to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "studio": {
        "description": "string",
        "is_hidden": true,
        "project": "string",
        "public": true,
        "studio_id": "string",
        "title": "string",
        "version": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `studio.description` | string | The tool description. |
| `studio.is_hidden` | boolean | Whether the tool is hidden. |
| `studio.project` | string | The Relevance AI project ID. |
| `studio.public` | boolean | Whether the tool is public. |
| `studio.studio_id` | string | The tool ID. |
| `studio.title` | string | The tool title. |
| `studio.version` | string | The tool version. |

## Native endpoint

Through the native Relevance AI API, this operation is `GET /studios/:toolId/get` (base URL `https://api-{{credentials.region}}.stack.tryrelevance.com/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tool.md) for the provider-specific parameters and requirements.

