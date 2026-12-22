# HeadshotPro: Get Model Photo

Retrieves a model photo from HeadshotPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/headshotPro/actions/get-model-photo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HeadshotPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/headshotPro/actions/get-model-photo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "string",
    "photoId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/headshotPro/actions/get-model-photo/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "string",
      "photoId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | ID of the model that owns the photo. |
| `photoId` | string | yes | ID of the photo to retrieve. |
| `include` | string | no | URL variants to include: main or all. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "photo": {},
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `photo` | object | Detailed photo payload. |
| `success` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native HeadshotPro API, this operation is `GET /organization/models/:modelId/photos/:photoId` (base URL `https://server.headshotpro.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-model-photo.md) for the provider-specific parameters and requirements.

