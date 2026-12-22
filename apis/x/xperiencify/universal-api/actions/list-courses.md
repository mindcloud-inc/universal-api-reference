# Xperiencify: List Courses

Retrieves courses from Xperiencify.

```
POST https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/list-courses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xperiencify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/list-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xperiencify/actions/list-courses/run', {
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
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": 1,
      "poster": "string",
      "slug": "string",
      "thumbnail": "string",
      "title": "string",
      "users": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `description` | string |  |
| `id` | number |  |
| `poster` | string |  |
| `slug` | string |  |
| `thumbnail` | string |  |
| `title` | string |  |
| `users` | array |  |

## Native endpoint

Through the native Xperiencify API, this operation is `GET /api/public/coach/courses/` (base URL `https://api.xperiencify.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-courses.md) for the provider-specific parameters and requirements.

