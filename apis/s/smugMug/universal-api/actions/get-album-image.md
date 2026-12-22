# SmugMug: Get Album Image



```
POST https://connect.mindcloud.co/v2/universal/apps/smugMug/actions/get-album-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmugMug `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smugMug/actions/get-album-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "albumKey": "string",
    "imageUriId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smugMug/actions/get-album-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "albumKey": "string",
      "imageUriId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `albumKey` | string | yes | SmugMug album key. |
| `imageUriId` | string | yes | SmugMug image identifier including any URI suffix. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Code": 1,
      "Message": "string",
      "Options": {},
      "Response": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Code` | number | Provider status code returned by SmugMug. |
| `Message` | string | Provider status message returned by SmugMug. |
| `Options` | object | Provider-declared request options and parameter metadata when returned by SmugMug. |
| `Response` | object | Raw SmugMug response payload for the requested resource or collection. |

## Native endpoint

Through the native SmugMug API, this operation is `GET /album/:albumKey/image/:imageUriId` (base URL `https://api.smugmug.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-album-image.md) for the provider-specific parameters and requirements.

