# Deep Infra Universal API Examples

These examples use the MindCloud API key and Deep Infra connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List OpenAI Models



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-open-ai-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-open-ai-models/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "id": "string",
      "metadata": {
        "contextLength": 1,
        "description": "string",
        "maxTokens": 1,
        "pricing": {
          "cacheReadTokens": 1,
          "inputTokens": 1,
          "outputTokens": 1
        },
        "tags": [
          "string"
        ]
      },
      "object": "string",
      "ownedBy": "Ava Chen",
      "parent": "string",
      "root": "string"
    }
  ],
  "meta": {}
}
```

See the full [List OpenAI Models action reference](actions/list-open-ai-models.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/deepInfra/latest/actions/list-open-ai-models).
