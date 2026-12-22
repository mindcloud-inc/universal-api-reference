# Pirsonal: Get Pirsonal Video Link

Retrieves a downloadable Pirsonal link for a video.

```
POST https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/get-pirsonal-video-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pirsonal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/get-pirsonal-video-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoID": "string",
    "pirsonalID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pirsonal/actions/get-pirsonal-video-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoID": "string",
      "pirsonalID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoID` | string | yes | ID of the video. |
| `pirsonalID` | string | yes | Pirsonal storage ID for the output file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "profile": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Video link ID. |
| `profile` | string | Video link profile. |
| `url` | string | Video download URL. |

## Native endpoint

Through the native Pirsonal API, this operation is `POST /api` (base URL `https://app.pirsonal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pirsonal-video-link.md) for the provider-specific parameters and requirements.

