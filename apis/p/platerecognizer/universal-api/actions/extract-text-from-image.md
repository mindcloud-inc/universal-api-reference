# Platerecognizer: Extract Text From Image

Extracts text from an image with Plate Recognizer OCR.

```
POST https://connect.mindcloud.co/v2/universal/apps/platerecognizer/actions/extract-text-from-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Platerecognizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/platerecognizer/actions/extract-text-from-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "odometer"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/platerecognizer/actions/extract-text-from-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "odometer"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uploadUrl` | string | no | Public URL of the image to process. |
| `upload` | file | no | Image file bytes or a base64-encoded image. |
| `type` | list<string> | yes | Type of text to extract: vin, trailer_id, or odometer. One of: `odometer`, `trailer_id`, `vin`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cameraId` | string | no | Unique camera identifier. |
| `timestamp` | date | no | UTC ISO 8601 timestamp for the capture. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cameraId": "string",
      "filename": "Ava Chen",
      "processingTime": 1,
      "results": [
        {
          "identifier": {
            "props": {
              "code": [
                {
                  "value": "string"
                }
              ],
              "confidence": 1,
              "orientation": [
                {
                  "value": "string"
                }
              ]
            },
            "type": "string"
          }
        }
      ],
      "timestamp": "2026-05-07T12:00:00.000Z",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cameraId` | string |  |
| `filename` | string |  |
| `processingTime` | number |  |
| `results[].identifier.props.code[].value` | string |  |
| `results[].identifier.props.confidence` | number |  |
| `results[].identifier.props.orientation[].value` | string |  |
| `results[].identifier.type` | string |  |
| `timestamp` | date |  |
| `version` | number |  |

## Native endpoint

Through the native Platerecognizer API, this operation is `POST /ocr/reader/` (base URL `https://api.platerecognizer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-text-from-image.md) for the provider-specific parameters and requirements.

