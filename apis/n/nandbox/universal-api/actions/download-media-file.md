# nandbox: Download Media File

Retrieves a media file from nandbox by media ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/nandbox/actions/download-media-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a nandbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nandbox/actions/download-media-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": "123456789.jpg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nandbox/actions/download-media-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaId": "123456789.jpg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaId` | string | yes | Unique media identifier returned by nandbox for a previously uploaded file. Example: `123456789.jpg`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | object | Raw binary response body returned by the nandbox download endpoint. |

## Native endpoint

Through the native nandbox API, this operation is `GET {{mediaId}}` (base URL `{{credentials.downloadServer}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-media-file.md) for the provider-specific parameters and requirements.

