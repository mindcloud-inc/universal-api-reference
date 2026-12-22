# XenForo: Delete Post

Deletes an existing post from XenForo.

```
POST https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/delete-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XenForo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/delete-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/delete-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the post to delete. Example: `456`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hardDelete` | boolean | no | If true, permanently delete the post instead of soft deleting it. |
| `reason` | string | no | Reason shown for a soft deletion. Example: `Duplicate post`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the post was deleted. |

## Native endpoint

Through the native XenForo API, this operation is `DELETE /posts/:id/` (base URL `{{credentials.baseUrl}}/2310/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-post.md) for the provider-specific parameters and requirements.

