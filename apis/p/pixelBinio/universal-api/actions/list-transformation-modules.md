# PixelBin.io: List Transformation Modules

Retrieves transformation modules from the PixelBin.io playground.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/list-transformation-modules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixelBin.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/list-transformation-modules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/list-transformation-modules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "delimiters": {},
      "plugins": [
        {}
      ],
      "presets": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `delimiters` | object | Transformation pattern delimiters. |
| `plugins` | array<object> | Available transformation modules. |
| `presets` | array<object> | Available transformation presets. |

## Native endpoint

Through the native PixelBin.io API, this operation is `GET /service/platform/assets/v1.0/playground/plugins` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transformation-modules.md) for the provider-specific parameters and requirements.

