# Hippo Video: Get Viewer Profile by Video

Retrieves viewer profiles for a Hippo Video video.

```
POST https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/get-viewer-profile-by-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hippo Video `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/get-viewer-profile-by-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/get-viewer-profile-by-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoId` | number | yes | ID of the video |

## Response

```json
{
  "success": true,
  "data": [
    {
      "loadMore": true,
      "nextPage": 1,
      "page": 1,
      "status": 1,
      "viewerProfile": [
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
| `loadMore` | boolean |  |
| `nextPage` | number |  |
| `page` | number |  |
| `status` | number |  |
| `viewerProfile[]` | array<object> |  |
| `viewerProfile[].browser` | string |  |
| `viewerProfile[].device` | string |  |
| `viewerProfile[].email` | string |  |
| `viewerProfile[].ip` | string |  |
| `viewerProfile[].lastViewedTime` | string |  |
| `viewerProfile[].location` | string |  |
| `viewerProfile[].os` | string |  |
| `viewerProfile[].precentagePlayed` | number |  |
| `viewerProfile[].refererUrl` | string |  |
| `viewerProfile[].videoId` | string |  |
| `viewerProfile[].viewerName` | string |  |
| `viewerProfile[].views` | number |  |

## Native endpoint

Through the native Hippo Video API, this operation is `GET /api/v1/me/video/viewer_profile` (base URL `https://www.hippovideo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-viewer-profile-by-video.md) for the provider-specific parameters and requirements.

