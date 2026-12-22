# Deep Infra: Get LoRA Status



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-lora-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-lora-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "loraName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-lora-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "loraName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `loraName` | string | yes | LoRA adapter name from the LoRA status URL path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "name": "Ava Chen",
      "progress": 1,
      "status": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider status message. |
| `name` | string | LoRA adapter name. |
| `progress` | number | Processing progress when returned. |
| `status` | string | LoRA processing status. |
| `updated_at` | string | Status update timestamp when returned. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/lora/:lora_name/status` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lora-status.md) for the provider-specific parameters and requirements.

