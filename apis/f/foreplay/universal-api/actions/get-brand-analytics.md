# Foreplay: Get Brand Analytics

Retrieves brand analytics data from Foreplay.

```
POST https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/get-brand-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Foreplay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/get-brand-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/get-brand-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The brand or page identifier to analyze. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_count": 1,
      "carousel": 1,
      "date": "2026-05-07T12:00:00.000Z",
      "dco": 1,
      "dpa": 1,
      "event": 1,
      "image": 1,
      "inactive_count": 1,
      "multi_images": 1,
      "multi_medias": 1,
      "multi_videos": 1,
      "page_like": 1,
      "text": 1,
      "video": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_count` | number |  |
| `carousel` | number |  |
| `date` | date |  |
| `dco` | number |  |
| `dpa` | number |  |
| `event` | number |  |
| `image` | number |  |
| `inactive_count` | number |  |
| `multi_images` | number |  |
| `multi_medias` | number |  |
| `multi_videos` | number |  |
| `page_like` | number |  |
| `text` | number |  |
| `video` | number |  |

## Native endpoint

Through the native Foreplay API, this operation is `GET /api/brand/analytics` (base URL `https://public.api.foreplay.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-brand-analytics.md) for the provider-specific parameters and requirements.

