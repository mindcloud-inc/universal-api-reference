# Stack AI: Get StackAI Provider



```
POST https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-stackai-provider/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stack AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-stackai-provider/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "providerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackAI/actions/get-stackai-provider/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "providerId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "action_count": 1,
      "color": "string",
      "description": "string",
      "icon": "string",
      "labels": [
        "string"
      ],
      "name": "Ava Chen",
      "provider_group": [
        "string"
      ],
      "provider_id": "string",
      "provider_version": "string",
      "tags": [
        "string"
      ],
      "trigger_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action_count` | number | How many actions the provider exposes. |
| `color` | string | The provider accent color. |
| `description` | string | The provider description. |
| `icon` | string | The provider icon URL. |
| `labels` | array<string> | Provider labels. |
| `name` | string | The provider name. |
| `provider_group` | array<string> | Provider group classifications. |
| `provider_id` | string | The provider identifier. |
| `provider_version` | string | The provider version. |
| `tags` | array<string> | Provider tags. |
| `trigger_count` | number | How many triggers the provider exposes. |

## Native endpoint

Through the native Stack AI API, this operation is `GET /tools/stackai/providers/:provider_id` (base URL `https://api.stack-ai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stackai-provider.md) for the provider-specific parameters and requirements.

