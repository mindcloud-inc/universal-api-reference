# Vooplayer: Get Video Metrics

Retrieves video analytics data from Vooplayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/get-video-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vooplayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/get-video-metrics/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vooplayer/actions/get-video-metrics/run', {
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
| `videoId` | number | yes | Video ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completitionRate": 1,
      "loads": 1,
      "playRate": 1,
      "plays": 1,
      "shares": 1,
      "watched": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completitionRate` | number | Completion rate. |
| `loads` | number | Total video loads. |
| `playRate` | number | Play rate. |
| `plays` | number | Total plays. |
| `shares` | number | Share count. |
| `watched` | number | Watched percentage. |

## Native endpoint

Through the native Vooplayer API, this operation is `GET /api/video/metrics` (base URL `https://api.spotlightr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-metrics.md) for the provider-specific parameters and requirements.

