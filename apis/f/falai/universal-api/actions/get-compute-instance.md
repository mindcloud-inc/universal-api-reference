# fal.ai: Get Compute Instance

Retrieves compute instance details from fal.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/falai/actions/get-compute-instance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a fal.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/falai/actions/get-compute-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/falai/actions/get-compute-instance/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Compute instance identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creator_user_nickname": "Ava Chen",
      "id": "string",
      "instance_type": "string",
      "ip": "string",
      "region": "string",
      "sector": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creator_user_nickname` | string |  |
| `id` | string |  |
| `instance_type` | string |  |
| `ip` | string |  |
| `region` | string |  |
| `sector` | string |  |
| `status` | string |  |

## Native endpoint

Through the native fal.ai API, this operation is `GET /compute/instances/:id` (base URL `https://api.fal.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-compute-instance.md) for the provider-specific parameters and requirements.

