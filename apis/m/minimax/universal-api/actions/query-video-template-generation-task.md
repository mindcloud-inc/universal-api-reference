# Minimax: Query Video Template Generation Task

Retrieves a video agent task status from Minimax.

```
POST https://connect.mindcloud.co/v2/universal/apps/minimax/actions/query-video-template-generation-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Minimax `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minimax/actions/query-video-template-generation-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minimax/actions/query-video-template-generation-task/run', {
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
      "base_resp": {
        "status_code": 1,
        "status_msg": "string"
      },
      "status": "string",
      "task_id": "string",
      "video_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base_resp` | object |  |
| `base_resp.status_code` | number |  |
| `base_resp.status_msg` | string |  |
| `status` | string |  |
| `task_id` | string |  |
| `video_url` | string |  |

## Native endpoint

Through the native Minimax API, this operation is `GET /v1/query/video_template_generation` (base URL `https://api.minimax.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-video-template-generation-task.md) for the provider-specific parameters and requirements.

