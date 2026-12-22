# Stack AI: List StackAI Triggers



```
POST https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/list-stackai-triggers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stack AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/list-stackai-triggers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/list-stackai-triggers/run', {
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
      "provider_id": "string",
      "triggers": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `provider_id` | string | The provider identifier. |
| `triggers` | array<string> | Available trigger identifiers for the provider. |

## Native endpoint

Through the native Stack AI API, this operation is `GET /tools/stackai/triggers` (base URL `https://api.stack-ai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stackai-triggers.md) for the provider-specific parameters and requirements.

