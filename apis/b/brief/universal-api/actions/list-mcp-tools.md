# Brief: List MCP Tools

Retrieves available MCP tools from Brief.

```
POST https://connect.mindcloud.co/v2/universal/apps/brief/actions/list-mcp-tools/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brief `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brief/actions/list-mcp-tools/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "tools-list",
    "mcpSessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brief/actions/list-mcp-tools/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "tools-list",
      "mcpSessionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `tools-list`. |
| `mcpSessionId` | string | yes | Session id returned by Initialize MCP Session response header. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tools": [
        {
          "annotations": {
            "readOnlyHint": true
          },
          "description": "string",
          "execution": {
            "taskSupport": "string"
          },
          "inputSchema": {
            "$schema": "string",
            "type": "string"
          },
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tools[].annotations.readOnlyHint` | boolean |  |
| `tools[].description` | string |  |
| `tools[].execution.taskSupport` | string |  |
| `tools[].inputSchema.$schema` | string |  |
| `tools[].inputSchema.type` | string |  |
| `tools[].name` | string |  |

## Native endpoint

Through the native Brief API, this operation is `POST /mcp` (base URL `https://app.briefhq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mcp-tools.md) for the provider-specific parameters and requirements.

