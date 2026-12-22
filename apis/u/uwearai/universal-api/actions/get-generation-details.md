# Uwear.ai: Get Generation Details

Retrieves generation details from Uwear.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-generation-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uwear.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-generation-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "generation_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-generation-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "generation_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `generation_id` | number | yes | Generation request ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar_id": 1,
      "clothing_item_ids": [
        1
      ],
      "created_at": "string",
      "feature_name": "Ava Chen",
      "generation_id": 1,
      "generation_results": [
        {}
      ],
      "num_images": 1,
      "outfit_id": 1,
      "payload": "string",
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
| `avatar_id` | number |  |
| `clothing_item_ids` | array<number> |  |
| `created_at` | string |  |
| `feature_name` | string |  |
| `generation_id` | number |  |
| `generation_results` | array<object> |  |
| `num_images` | number |  |
| `outfit_id` | number |  |
| `payload` | string |  |
| `status` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Uwear.ai API, this operation is `GET /api/v1/generation/:generation_id` (base URL `https://api.uwear.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-generation-details.md) for the provider-specific parameters and requirements.

