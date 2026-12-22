# Uwear.ai: Get Avatar Details

Retrieves avatar details from Uwear.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-avatar-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uwear.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-avatar-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "avatar_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uwearai/actions/get-avatar-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "avatar_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `avatar_id` | number | yes | Avatar ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "age": 1,
      "avatar_description": "string",
      "avatar_id": 1,
      "avatar_name": "Ava Chen",
      "avatar_url": "https://example.com",
      "body": "string",
      "created_at": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `age` | number |  |
| `avatar_description` | string |  |
| `avatar_id` | number |  |
| `avatar_name` | string |  |
| `avatar_url` | string |  |
| `body` | string |  |
| `created_at` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Uwear.ai API, this operation is `GET /api/v1/avatar/:avatar_id` (base URL `https://api.uwear.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-avatar-details.md) for the provider-specific parameters and requirements.

