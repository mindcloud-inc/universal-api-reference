# HTML/CSS to Image app: Delete Image



```
POST https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/delete-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HTML/CSS to Image app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/delete-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/delete-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageId` | string | yes | Identifier of the image to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "imageId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `imageId` | string | Identifier of the deleted image echoed by the wrapper. |

## Native endpoint

Through the native HTML/CSS to Image app API, this operation is `DELETE /v1/image/:imageId` (base URL `https://hcti.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-image.md) for the provider-specific parameters and requirements.

