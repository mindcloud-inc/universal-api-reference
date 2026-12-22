# Deep Infra: List OpenRouter Models



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-open-router-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-open-router-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-open-router-models/run', {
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
      "architecture": {},
      "context_length": 1,
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "pricing": {},
      "top_provider": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `architecture` | object | Model architecture metadata. |
| `context_length` | number | Maximum context length. |
| `description` | string | Model description. |
| `id` | string | OpenRouter-compatible model identifier. |
| `name` | string | Model display name. |
| `pricing` | object | OpenRouter-style pricing metadata. |
| `top_provider` | object | Top provider metadata. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /openrouter/models` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-open-router-models.md) for the provider-specific parameters and requirements.

