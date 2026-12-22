# ModelsLab: Generate Text To Video

Creates a video from text in ModelsLab.

```
POST https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/generate-text-to-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ModelsLab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/generate-text-to-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modelsLab/actions/generate-text-to-video/run', {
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
| `model_id` | string | no | Video model ID, for example wan2.2. |
| `prompt` | string | no | Text prompt describing the generated video. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "eta": 1,
      "fetch_result": "string",
      "generationTime": 1,
      "id": 1,
      "message": "string",
      "output": [
        "string"
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `eta` | number |  |
| `fetch_result` | string |  |
| `generationTime` | number |  |
| `id` | number |  |
| `message` | string |  |
| `output` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native ModelsLab API, this operation is `POST /v6/video/text2video` (base URL `https://modelslab.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-text-to-video.md) for the provider-specific parameters and requirements.

