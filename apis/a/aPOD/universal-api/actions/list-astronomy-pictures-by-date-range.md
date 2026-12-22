# APOD: List Astronomy Pictures by Date Range

Retrieves APOD entries from NASA by date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/aPOD/actions/list-astronomy-pictures-by-date-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a APOD `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aPOD/actions/list-astronomy-pictures-by-date-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2017-07-08"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aPOD/actions/list-astronomy-pictures-by-date-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2017-07-08"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | date | yes | Start of the APOD date range in YYYY-MM-DD format. Example: `2017-07-08`. |
| `endDate` | date | no | End of the APOD date range in YYYY-MM-DD format. Defaults to today when omitted. Example: `2017-07-10`. |
| `thumbs` | boolean | no | Return thumbnail URLs when APOD media entries are videos. Default: `false`. |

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
| `copyright` | string | Copyright holder when the entry is not public domain. |
| `date` | date | APOD date. |
| `explanation` | string | NASA explanation text for the APOD entry. |
| `hdurl` | string | High-resolution image URL when NASA provides one. |
| `media_type` | string | Media type returned by NASA, usually image or video. |
| `service_version` | string | NASA APOD service version. |
| `thumbnail_url` | string | Video thumbnail URL when thumbs is enabled and the entry is a video. |
| `title` | string | APOD title. |
| `url` | string | Primary image or video URL. |

## Native endpoint

Through the native APOD API, this operation is `GET /planetary/apod` (base URL `https://api.nasa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-astronomy-pictures-by-date-range.md) for the provider-specific parameters and requirements.

