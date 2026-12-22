# Hippo Video: List Videos

Retrieves videos from the Hippo Video library.

```
POST https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hippo Video `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | yes | Page number of the list |
| `categoryId` | number | no | ID of the category or folder |
| `videoType` | string | no | Type of video such as library or testimonial |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "hasNextPage": true,
      "page": 1,
      "videos": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `hasNextPage` | boolean |  |
| `page` | number |  |
| `videos[]` | array<object> |  |
| `videos[].categoryId` | number |  |
| `videos[].categoryLink` | string |  |
| `videos[].categoryName` | string |  |
| `videos[].createdAt` | string |  |
| `videos[].duration` | string |  |
| `videos[].embedUrl` | string |  |
| `videos[].formValues` | object |  |
| `videos[].formValues.name` | string |  |
| `videos[].id` | number |  |
| `videos[].shareThumbnail` | string |  |
| `videos[].shareUrl` | string |  |
| `videos[].thumbnail` | string |  |
| `videos[].title` | string |  |
| `videos[].token` | string |  |

## Native endpoint

Through the native Hippo Video API, this operation is `GET /api/v1/me/videos/list` (base URL `https://www.hippovideo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-videos.md) for the provider-specific parameters and requirements.

