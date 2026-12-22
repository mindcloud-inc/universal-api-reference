# api4ai: Run Virtual Try-On with Person File and Apparel URL

Runs virtual try-on from a person file and apparel URL in api4ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/run-virtual-try-on-with-person-file-and-apparel-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a api4ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/run-virtual-try-on-with-person-file-and-apparel-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "image": "string",
    "urlApparel": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/run-virtual-try-on-with-person-file-and-apparel-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "image": "string",
      "urlApparel": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `image` | file | yes | Person image file to use for the try-on request. |
| `urlApparel` | string | yes | Publicly reachable apparel image URL for the try-on request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": {
        "entities": {
          "format": "string",
          "image": "string",
          "kind": "string",
          "name": "Ava Chen",
          "objects": [
            {}
          ],
          "representation": "string"
        },
        "height": 1,
        "md5": "string",
        "name": "Ava Chen",
        "status": {
          "code": "string",
          "message": "string"
        },
        "width": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | Transformation results. |
| `results.entities.format` | string | Output image format. |
| `results.entities.image` | string | Output image URL. |
| `results.entities.kind` | string | Output entity kind. |
| `results.entities.name` | string | Output entity name. |
| `results.entities.objects` | array<object> | Detected objects in the output. |
| `results.entities.representation` | string | Output representation type. |
| `results.height` | number | Output image height in pixels. |
| `results.md5` | string | Processed image content hash. |
| `results.name` | string | Processed image name. |
| `results.status.code` | string | Processing status code. |
| `results.status.message` | string | Processing status message. |
| `results.width` | number | Output image width in pixels. |

## Native endpoint

Through the native api4ai API, this operation is `POST /virtual-try-on/v1/results` (base URL `https://api4ai.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-virtual-try-on-with-person-file-and-apparel-url.md) for the provider-specific parameters and requirements.

