# Cloud CLI: List AI Agent Models

Retrieves supported AI agent models from Cloud CLI.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/list-ai-agent-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloud CLI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/list-ai-agent-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/list-ai-agent-models/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultModel": "string",
      "options": [
        {
          "label": "string",
          "value": "string"
        }
      ],
      "provider": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultModel` | string |  |
| `options[].label` | string |  |
| `options[].value` | string |  |
| `provider` | string |  |

## Native endpoint

Through the native Cloud CLI API, this operation is `GET /agent/models` (base URL `https://cloudcli.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ai-agent-models.md) for the provider-specific parameters and requirements.

