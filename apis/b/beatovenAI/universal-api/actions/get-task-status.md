# Beatoven AI: Get Task Status

Retrieves composition task status from Beatoven AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/beatovenAI/actions/get-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beatoven AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beatovenAI/actions/get-task-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beatovenAI/actions/get-task-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | Beatoven composition task ID returned by a compose request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {
        "duration": 1,
        "prompt": {
          "text": "string"
        },
        "stems_url": {
          "bass": "https://example.com",
          "chords": "https://example.com",
          "melody": "https://example.com",
          "percussion": "https://example.com"
        },
        "track_id": "string",
        "track_url": "https://example.com"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta.duration` | number |  |
| `meta.prompt.text` | string |  |
| `meta.stems_url.bass` | string |  |
| `meta.stems_url.chords` | string |  |
| `meta.stems_url.melody` | string |  |
| `meta.stems_url.percussion` | string |  |
| `meta.track_id` | string |  |
| `meta.track_url` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Beatoven AI API, this operation is `GET /tasks/:taskId` (base URL `https://public-api.beatoven.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-status.md) for the provider-specific parameters and requirements.

