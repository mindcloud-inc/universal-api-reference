# Brief: Call MCP Tool

Calls an MCP tool in Brief by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/brief/actions/call-mcp-tool/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brief `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brief/actions/call-mcp-tool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "tool-call",
    "mcpSessionId": "string",
    "params.name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brief/actions/call-mcp-tool/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "tool-call",
      "mcpSessionId": "string",
      "params.name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `tool-call`. |
| `mcpSessionId` | string | yes | Session id returned by Initialize MCP Session response header. |
| `params.arguments` | object | no | Default: `{}`. |
| `params.name` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": [
        {
          "text": "string",
          "type": "string"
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
| `content[].text` | string |  |
| `content[].type` | string |  |

## Native endpoint

Through the native Brief API, this operation is `POST /mcp` (base URL `https://app.briefhq.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/call-mcp-tool.md) for the provider-specific parameters and requirements.

