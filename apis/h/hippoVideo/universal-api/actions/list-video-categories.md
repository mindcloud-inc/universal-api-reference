# Hippo Video: List Video Categories

Retrieves video categories from Hippo Video.

```
POST https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-video-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hippo Video `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-video-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-video-categories/run', {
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
      "categories": [
        [
          {}
        ]
      ],
      "code": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories[]` | array<object> |  |
| `categories[].createdAt` | string |  |
| `categories[].createdBy` | string |  |
| `categories[].id` | number |  |
| `categories[].name` | string |  |
| `categories[].numVideos` | number |  |
| `code` | number |  |

## Native endpoint

Through the native Hippo Video API, this operation is `GET /api/v1/me/video/categories` (base URL `https://www.hippovideo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-video-categories.md) for the provider-specific parameters and requirements.

