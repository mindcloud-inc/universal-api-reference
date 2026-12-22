# Mallabe: Get Image Metadata

Retrieves metadata for an image from Mallabe.

```
POST https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-image-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mallabe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-image-metadata/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mallabe/actions/get-image-metadata/run', {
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
| `url` | string | yes | Publicly accessible image URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": 1,
      "density": 1,
      "depth": "string",
      "format": "string",
      "hasAlpha": true,
      "hasProfile": true,
      "height": 1,
      "isProgressive": true,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channels` | number |  |
| `density` | number |  |
| `depth` | string |  |
| `format` | string |  |
| `hasAlpha` | boolean |  |
| `hasProfile` | boolean |  |
| `height` | number |  |
| `isProgressive` | boolean |  |
| `width` | number |  |

## Native endpoint

Through the native Mallabe API, this operation is `POST /images/metadata` (base URL `https://mallabe.p.rapidapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-image-metadata.md) for the provider-specific parameters and requirements.

