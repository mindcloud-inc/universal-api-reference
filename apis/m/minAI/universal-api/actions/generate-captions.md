# 1minAI: Generate captions

Creates captions and transcripts for video in 1minAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/minAI/actions/generate-captions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1minAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minAI/actions/generate-captions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoUrl": "videos/2026_04_22_17_51_56_029_1minai-sample.mp4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minAI/actions/generate-captions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoUrl": "videos/2026_04_22_17_51_56_029_1minai-sample.mp4"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoUrl` | string | yes | Example: `videos/2026_04_22_17_51_56_029_1minai-sample.mp4`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language` | string | no | Default: `en`. |
| `responseFormat` | list | no | One of: `JSON`, `SRT`, `Text`, `VTT`, `Verbose JSON`. Default: `verbose_json`. |
| `timestampGranularities` | string | no | Default: `segment`. Example: `segment,word`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aiRecord": {},
      "temporaryUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiRecord` | object |  |
| `temporaryUrl` | string |  |

## Native endpoint

Through the native 1minAI API, this operation is `POST /api/features` (base URL `https://api.1min.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-captions.md) for the provider-specific parameters and requirements.

