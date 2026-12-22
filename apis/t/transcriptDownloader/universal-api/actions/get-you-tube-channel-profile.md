# Transcript Downloader: Get YouTube Channel Profile

Retrieves a YouTube channel profile from Transcript Downloader.

```
POST https://connect.mindcloud.co/v2/universal/apps/transcriptDownloader/actions/get-you-tube-channel-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transcript Downloader `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transcriptDownloader/actions/get-you-tube-channel-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transcriptDownloader/actions/get-you-tube-channel-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | The YouTube channel URL. |
| `includeWebhook` | string | no | A public webhook URL to receive the completed result. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cost": "string",
      "country": "string",
      "creationDate": "string",
      "description": "string",
      "download": {
        "cost": "string",
        "createdAt": "string",
        "id": "string",
        "response": "string",
        "status": "string",
        "type": "string",
        "youtubeVideoId": "string"
      },
      "source": "string",
      "status": "string",
      "subscriberCount": 1,
      "thumbnail": "string",
      "title": "string",
      "totalMedia": 1,
      "totalViews": 1,
      "url": "https://example.com",
      "videos": [
        {
          "duration": 1,
          "publishedAt": "string",
          "thumbnail": "string",
          "title": "string",
          "youtubeId": "string"
        }
      ],
      "youtubeId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cost` | string |  |
| `country` | string |  |
| `creationDate` | string |  |
| `description` | string |  |
| `download` | object |  |
| `download.cost` | string |  |
| `download.createdAt` | string |  |
| `download.id` | string |  |
| `download.response` | string |  |
| `download.status` | string |  |
| `download.type` | string |  |
| `download.youtubeVideoId` | string |  |
| `source` | string |  |
| `status` | string |  |
| `subscriberCount` | number |  |
| `thumbnail` | string |  |
| `title` | string |  |
| `totalMedia` | number |  |
| `totalViews` | number |  |
| `url` | string |  |
| `videos` | array<object> |  |
| `videos[].duration` | number |  |
| `videos[].publishedAt` | string |  |
| `videos[].thumbnail` | string |  |
| `videos[].title` | string |  |
| `videos[].youtubeId` | string |  |
| `youtubeId` | string |  |

## Native endpoint

Through the native Transcript Downloader API, this operation is `POST /api/channel/profile` (base URL `https://dashboard.transcriptdownloader.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-you-tube-channel-profile.md) for the provider-specific parameters and requirements.

