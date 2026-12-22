# Pinboard: List Recent Posts



```
POST https://connect.mindcloud.co/v2/universal/apps/pinboard/actions/list-recent-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinboard/actions/list-recent-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinboard/actions/list-recent-posts/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | number | no | Number of results to return. |
| `tag` | string | no | Filter by up to three tags. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "posts": [
        {}
      ],
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date | Timestamp for the response payload. |
| `posts` | array<object> | Recent bookmarks. |
| `user` | string | Pinboard username. |

## Native endpoint

Through the native Pinboard API, this operation is `GET /posts/recent` (base URL `https://api.pinboard.in/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recent-posts.md) for the provider-specific parameters and requirements.

