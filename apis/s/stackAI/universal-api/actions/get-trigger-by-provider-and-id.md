# Stack AI: Get Trigger by Provider and ID



```
POST https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-trigger-by-provider-and-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stack AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-trigger-by-provider-and-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "providerId": "string",
    "triggerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-trigger-by-provider-and-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "providerId": "string",
      "triggerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `providerId` | string | yes | The provider identifier. |
| `triggerId` | string | yes | The trigger identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "can_get_test_samples": true,
      "description": "string",
      "input_param_count": 1,
      "name": "Ava Chen",
      "output_param_count": 1,
      "provider_id": "string",
      "supports_test_ui": true,
      "tags": [
        "string"
      ],
      "trigger_id": "string",
      "trigger_type": "string",
      "webhook_requires_verification": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `can_get_test_samples` | boolean | Whether test samples are available. |
| `description` | string | The trigger description. |
| `input_param_count` | number | How many input parameters the trigger exposes. |
| `name` | string | The trigger name. |
| `output_param_count` | number | How many output parameters the trigger exposes. |
| `provider_id` | string | The provider identifier. |
| `supports_test_ui` | boolean | Whether test UI is supported. |
| `tags` | array<string> | Trigger tags. |
| `trigger_id` | string | The trigger identifier. |
| `trigger_type` | string | The trigger type. |
| `webhook_requires_verification` | boolean | Whether webhook verification is required. |

## Native endpoint

Through the native Stack AI API, this operation is `GET /tools/stackai/providers/:provider_id/triggers/:trigger_id` (base URL `https://api.stack-ai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-trigger-by-provider-and-id.md) for the provider-specific parameters and requirements.

