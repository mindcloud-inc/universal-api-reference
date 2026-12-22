# Relevance AI: List Agent Tools



```
POST https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-agent-tools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Relevance AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-agent-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/relevanceAI/actions/list-agent-tools/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action_id": "string",
      "description": "string",
      "project": "string",
      "studio_id": "string",
      "title": "string",
      "type": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action_id` | string | The agent action ID. |
| `description` | string | The tool description. |
| `project` | string | The Relevance AI project ID. |
| `studio_id` | string | The tool ID. |
| `title` | string | The tool title. |
| `type` | string | The attached action type. |
| `version` | string | The attached tool version. |

## Native endpoint

Through the native Relevance AI API, this operation is `POST /agents/tools/list` (base URL `https://api-{{credentials.region}}.stack.tryrelevance.com/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-agent-tools.md) for the provider-specific parameters and requirements.

