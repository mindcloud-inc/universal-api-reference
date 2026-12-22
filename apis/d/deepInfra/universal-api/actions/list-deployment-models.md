# Deep Infra: List Deployment Models



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-deployment-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-deployment-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-deployment-models/run', {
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
      "gpu": "string",
      "is_custom_deployable": true,
      "model_name": "Ava Chen",
      "tags": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Model description. |
| `gpu` | string | GPU class when returned. |
| `is_custom_deployable` | boolean | Whether the model supports custom deployment. |
| `model_name` | string | Deployable model identifier. |
| `tags` | array<string> | Model capability tags. |
| `type` | string | Model task type. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /models/deployment/list` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deployment-models.md) for the provider-specific parameters and requirements.

