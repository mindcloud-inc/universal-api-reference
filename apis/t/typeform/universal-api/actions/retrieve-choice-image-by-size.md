# Typeform: Retrieve Choice Image by Size



```
POST https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-choice-image-by-size/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typeform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-choice-image-by-size/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageId": "string",
    "size": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typeform/actions/retrieve-choice-image-by-size/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageId": "string",
      "size": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageId` | string | yes | Typeform image identifier. |
| `size` | string | yes | Image size variant. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avgColor": "string",
      "fileName": "Ava Chen",
      "hasAlpha": true,
      "height": 1,
      "id": "string",
      "mediaType": "string",
      "src": "string",
      "uploadSource": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avgColor` | string | Average image color. |
| `fileName` | string | Image file name. |
| `hasAlpha` | boolean | Whether image has alpha channel. |
| `height` | number | Image height in pixels. |
| `id` | string | Image ID. |
| `mediaType` | string | Image media type. |
| `src` | string | Image source URL. |
| `uploadSource` | string | Upload source. |
| `width` | number | Image width in pixels. |

## Native endpoint

Through the native Typeform API, this operation is `GET /images/:imageId/choice/:size` (base URL `https://api.typeform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-choice-image-by-size.md) for the provider-specific parameters and requirements.

