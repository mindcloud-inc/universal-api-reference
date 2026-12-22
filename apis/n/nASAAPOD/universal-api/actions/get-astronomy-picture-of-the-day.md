# NASA APOD: Get Astronomy Picture of the Day



```
POST https://connect.mindcloud.co/v2/universal/apps/nASAAPOD/actions/get-astronomy-picture-of-the-day/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NASA APOD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nASAAPOD/actions/get-astronomy-picture-of-the-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nASAAPOD/actions/get-astronomy-picture-of-the-day/run', {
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
| `date` | date | no | Optional APOD date in YYYY-MM-DD. Leave empty for today. |
| `thumbs` | boolean | no | When true, NASA includes thumbnail_url for video APODs. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "copyright": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "explanation": "string",
      "hdurl": "https://example.com",
      "media_type": "string",
      "service_version": "string",
      "thumbnail_url": "https://example.com",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `copyright` | string | Optional copyright holder; present when the item is not public domain. |
| `date` | date | APOD date. |
| `explanation` | string | NASA's description of the APOD. |
| `hdurl` | string | Optional high-resolution image URL. |
| `media_type` | string | Media type, such as image or video. |
| `service_version` | string | APOD service version. |
| `thumbnail_url` | string | Optional video thumbnail URL when thumbs is requested. |
| `title` | string | APOD title. |
| `url` | string | Media URL. |

## Native endpoint

Through the native NASA APOD API, this operation is `GET /planetary/apod` (base URL `https://api.nasa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-astronomy-picture-of-the-day.md) for the provider-specific parameters and requirements.

