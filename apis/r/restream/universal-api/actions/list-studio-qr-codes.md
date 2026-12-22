# Restream: List Studio QR Codes

Retrieves studio QR codes from Restream.

```
POST https://connect.mindcloud.co/v2/universal/apps/restream/actions/list-studio-qr-codes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Restream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/restream/actions/list-studio-qr-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/restream/actions/list-studio-qr-codes/run', {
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
      "qrCodes": [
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
| `qrCodes` | array<object> |  |

## Native endpoint

Through the native Restream API, this operation is `GET /user/studio/qr-codes` (base URL `https://api.restream.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-studio-qr-codes.md) for the provider-specific parameters and requirements.

