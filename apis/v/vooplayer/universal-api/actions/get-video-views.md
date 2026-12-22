# Vooplayer: Get Video Views

Retrieves video view records from Vooplayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/get-video-views/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vooplayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/get-video-views/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/get-video-views/run', {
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
| `videoId` | number | yes | Video metrics ID. |
| `customViewerId` | string | no | ID or email of a known viewer. |
| `onlyWatched` | boolean | no | Return only views with percentWatched greater than 1. |
| `allViews` | boolean | no | Disable data pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "current_page": 1,
      "data": [
        {}
      ],
      "from": 1,
      "last_page": 1,
      "next_page_url": "https://example.com",
      "per_page": 1,
      "prev_page_url": "https://example.com",
      "summary": {
        "totalTime": 1
      },
      "to": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `current_page` | number | Current page number. |
| `data` | array<object> | View records. |
| `from` | number | First row position in this page when available. |
| `last_page` | number | Last page number. |
| `next_page_url` | string | Next page URL when available. |
| `per_page` | number | Page size. |
| `prev_page_url` | string | Previous page URL when available. |
| `summary` | object | Summary metrics object. |
| `summary.totalTime` | number | Total watched time across matched views. |
| `to` | number | Last row position in this page when available. |
| `total` | number | Total views returned by the query. |

## Native endpoint

Through the native Vooplayer API, this operation is `GET /api/views/getViews` (base URL `https://api.spotlightr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-views.md) for the provider-specific parameters and requirements.

