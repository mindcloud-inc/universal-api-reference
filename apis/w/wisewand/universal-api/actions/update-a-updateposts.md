# Wisewand: Update a updateposts

Updates an existing update post in your Wisewand workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/update-a-updateposts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wisewand `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/update-a-updateposts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "test-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wisewand/actions/update-a-updateposts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "test-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Wisewand path parameter `id`. Default: `test-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cover_image": "string",
      "created_at": "string",
      "data": {},
      "id": "string",
      "is_published": true,
      "last_output_id": "string",
      "maker_id": "string",
      "name": "Ava Chen",
      "project_id": "string",
      "status": "string",
      "status_detail": "string",
      "title": "string",
      "updated_at": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cover_image` | string |  |
| `created_at` | string |  |
| `data` | object |  |
| `id` | string |  |
| `is_published` | boolean |  |
| `last_output_id` | string |  |
| `maker_id` | string |  |
| `name` | string |  |
| `project_id` | string |  |
| `status` | string |  |
| `status_detail` | string |  |
| `title` | string |  |
| `updated_at` | string |  |
| `user_id` | string |  |

## Native endpoint

Through the native Wisewand API, this operation is `PATCH /v1/updateposts/:id` (base URL `https://api.wisewand.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-a-updateposts.md) for the provider-specific parameters and requirements.

