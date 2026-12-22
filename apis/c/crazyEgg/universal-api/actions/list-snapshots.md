# Crazy Egg: List Snapshots



```
POST https://connect.mindcloud.co/v2/universal/apps/crazyEgg/actions/list-snapshots/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crazy Egg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crazyEgg/actions/list-snapshots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crazyEgg/actions/list-snapshots/run', {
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
      "description": "string",
      "device": "string",
      "expires_at": "string",
      "heatmap_generation_status": "string",
      "heatmap_url": "https://example.com",
      "id": "string",
      "max_visits": 1,
      "name": "Ava Chen",
      "processing_status": "string",
      "sampling_ratio": 1,
      "screenshot_url": "https://example.com",
      "source_url": "https://example.com",
      "starts_at": "string",
      "status": "string",
      "thumbnail_url": "https://example.com",
      "url_matching_rules": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `device` | string |  |
| `expires_at` | string |  |
| `heatmap_generation_status` | string |  |
| `heatmap_url` | string |  |
| `id` | string |  |
| `max_visits` | number |  |
| `name` | string |  |
| `processing_status` | string |  |
| `sampling_ratio` | number |  |
| `screenshot_url` | string |  |
| `source_url` | string |  |
| `starts_at` | string |  |
| `status` | string |  |
| `thumbnail_url` | string |  |
| `url_matching_rules` | string |  |

## Native endpoint

Through the native Crazy Egg API, this operation is `GET /snapshots.json` (base URL `https://app.crazyegg.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-snapshots.md) for the provider-specific parameters and requirements.

