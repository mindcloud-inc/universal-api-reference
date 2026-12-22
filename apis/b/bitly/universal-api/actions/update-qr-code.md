# Bitly: Update QR Code

Updates an existing QR code in Bitly.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitly/actions/update-qr-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/update-qr-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "qrcodeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/update-qr-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "qrcodeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `qrcodeId` | string | yes |  |
| `title` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "created": "string",
      "groupGuid": "string",
      "longUrls": [
        "https://example.com"
      ],
      "qrcodeId": "string",
      "qrCodeType": "string",
      "title": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `created` | string |  |
| `groupGuid` | string |  |
| `longUrls[]` | string |  |
| `qrcodeId` | string |  |
| `qrCodeType` | string |  |
| `title` | string |  |
| `updated` | string |  |

## Native endpoint

Through the native Bitly API, this operation is `PATCH /qr-codes/:qrcode_id` (base URL `https://api-ssl.bitly.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-qr-code.md) for the provider-specific parameters and requirements.

