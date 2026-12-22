# PixelBin.io: Update Transformation Module Credentials

Updates transformation module credentials in PixelBin.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/update-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixelBin.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/update-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "credentials": {},
    "pluginId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/update-credentials/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "credentials": {},
      "pluginId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `credentials` | object | yes | Replacement credential object for the transformation module. |
| `pluginId` | string | yes | Transformation module identifier whose credentials you want to update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "credentials": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credentials` | object | Updated transformation module credentials returned by PixelBin. |

## Native endpoint

Through the native PixelBin.io API, this operation is `PATCH /service/platform/assets/v1.0/credentials/:pluginId` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-credentials.md) for the provider-specific parameters and requirements.

