# DeepImage: Queue Image Processing Job

Queues an image processing job in DeepImage.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepImage/actions/queue-image-processing-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeepImage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepImage/actions/queue-image-processing-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepImage/actions/queue-image-processing-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Public URL of the source image to queue for processing. |
| `preset` | string | no | Optional DeepImage preset name, such as ecommerce or real_estate. |
| `output_format` | string | no | Optional output image format: jpg, jpeg, png, or webp. |
| `quality` | number | no | Optional output quality from 0 to 100. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "job": "string",
      "queue": 1,
      "result_url": "https://example.com",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `job` | string | DeepImage processing job identifier. |
| `queue` | number | Queue position when DeepImage reports it. |
| `result_url` | string | URL of the processed image when available. |
| `status` | string | Processing status returned by DeepImage. |

## Native endpoint

Through the native DeepImage API, this operation is `POST /rest_api/process` (base URL `https://deep-image.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/queue-image-processing-job.md) for the provider-specific parameters and requirements.

