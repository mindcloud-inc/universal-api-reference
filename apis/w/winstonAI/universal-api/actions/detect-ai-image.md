# Winston AI: Detect AI Image



```
POST https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/detect-ai-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Winston AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/detect-ai-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/image.jpg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/winstonAI/actions/detect-ai-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/image.jpg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Public image URL to scan for AI generation signals. Example: `https://example.com/image.jpg`. |
| `version` | string | no | The Winston AI image model version to use. Example: `latest`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ai_probability": 1,
      "ai_watermark_detected": true,
      "ai_watermark_issuers": [
        "string"
      ],
      "c2pa": {},
      "credits_remaining": 1,
      "credits_used": 1,
      "exif": {},
      "human_probability": 1,
      "metadata": {},
      "mime_type": "string",
      "score": 1,
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ai_probability` | number | Probability that the image was created by AI. |
| `ai_watermark_detected` | boolean | Whether an AI watermark was detected. |
| `ai_watermark_issuers` | array<string> | Detected AI watermark issuers. |
| `c2pa` | object | C2PA provenance metadata when present. |
| `credits_remaining` | number | Remaining Winston AI credits after the scan. |
| `credits_used` | number | Credits consumed by the image scan. |
| `exif` | object | Extracted EXIF and related image metadata. |
| `human_probability` | number | Probability that the image was created by a human. |
| `metadata` | object | Technical image metadata such as dimensions and format. |
| `mime_type` | string | Mime type of the analyzed image. |
| `score` | number | Human-likelihood score for the scanned image. |
| `version` | string | Image model version used for the prediction. |

## Native endpoint

Through the native Winston AI API, this operation is `POST /v2/image-detection` (base URL `https://api.gowinston.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-ai-image.md) for the provider-specific parameters and requirements.

