# Canny: List Comments

Retrieves all available comments from Canny.

```
POST https://connect.mindcloud.co/v2/universal/apps/canny/actions/list-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Canny `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canny/actions/list-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/canny/actions/list-comments/run', {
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
      "author": {},
      "board": {},
      "created": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "imageURLs": [
        "https://example.com"
      ],
      "internal": true,
      "likeCount": 1,
      "mentions": [
        {}
      ],
      "parentID": "string",
      "post": {},
      "private": true,
      "reactions": {},
      "status": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object |  |
| `board` | object |  |
| `created` | date |  |
| `id` | string |  |
| `imageURLs` | array<string> |  |
| `internal` | boolean |  |
| `likeCount` | number |  |
| `mentions` | array<object> |  |
| `parentID` | string |  |
| `post` | object |  |
| `private` | boolean |  |
| `reactions` | object |  |
| `status` | string |  |
| `value` | string |  |

## Native endpoint

Through the native Canny API, this operation is `POST /v1/comments/list` (base URL `https://canny.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-comments.md) for the provider-specific parameters and requirements.

