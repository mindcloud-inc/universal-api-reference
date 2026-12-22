# Ritekit: Extract Top Image From URL

Retrieves the top image from a URL with Ritekit.

```
POST https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/extract-top-image-from-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ritekit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/extract-top-image-from-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ritekit/actions/extract-top-image-from-url/run', {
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
| `url` | string | yes | URL to extract the top image from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "result": true,
      "top_image": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `result` | boolean |  |
| `top_image` | string |  |

## Native endpoint

Through the native Ritekit API, this operation is `GET /v2/image/extract-image` (base URL `https://api.ritekit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-top-image-from-url.md) for the provider-specific parameters and requirements.

