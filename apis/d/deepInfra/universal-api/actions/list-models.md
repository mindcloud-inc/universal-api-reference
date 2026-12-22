# Deep Infra: List Models



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-models/run', {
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
      "description": "string",
      "featured": true,
      "model_name": "Ava Chen",
      "pricing": {},
      "public": true,
      "tags": [
        "string"
      ],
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
| `description` | string | Model description. |
| `featured` | boolean | Whether the model is featured. |
| `model_name` | string | Deep Infra model identifier. |
| `pricing` | object | Pricing metadata when returned. |
| `public` | boolean | Whether the model is public. |
| `tags` | array<string> | Model capability tags. |
| `type` | string | Model task type. |
| `version` | string | Model version identifier. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /models/list` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-models.md) for the provider-specific parameters and requirements.

