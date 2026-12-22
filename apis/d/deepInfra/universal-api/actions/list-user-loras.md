# Deep Infra: List User LoRAs



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-user-loras/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-user-loras/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/list-user-loras/run', {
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
      "base_model": "string",
      "created_at": "string",
      "display_name": "Ava Chen",
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base_model` | string | Base model for the LoRA adapter. |
| `created_at` | string | Creation timestamp when returned. |
| `display_name` | string | User LoRA display name. |
| `name` | string | User LoRA adapter name. |
| `status` | string | LoRA adapter status. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/user/loras` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-loras.md) for the provider-specific parameters and requirements.

