# NiftyImages: Update Photoshop Text Layer

Updates a Photoshop text layer in NiftyImages.

```
POST https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/update-photoshop-text-layer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NiftyImages `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/update-photoshop-text-layer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "Layers[]": [
      {}
    ],
    "Layers[].LayerName": "Ava Chen",
    "Layers[].TextValue": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/update-photoshop-text-layer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "Layers[]": [{}],
      "Layers[].LayerName": "Ava Chen",
      "Layers[].TextValue": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | NiftyImages image URL. |
| `Layers[]` | array<object> | yes | PSD layers to update. |
| `Layers[].LayerName` | string | yes | Layer name. |
| `Layers[].TextValue` | string | yes | Text value to apply to the layer. |
| `Layers[].TextColor` | string | no | Optional text color for the layer. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Hide": true,
      "LayerName": "Ava Chen",
      "TextColor": "string",
      "TextValue": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Hide` | boolean |  |
| `LayerName` | string |  |
| `TextColor` | string |  |
| `TextValue` | string |  |

## Native endpoint

Through the native NiftyImages API, this operation is `PUT /Psd` (base URL `https://api.niftyimages.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-photoshop-text-layer.md) for the provider-specific parameters and requirements.

