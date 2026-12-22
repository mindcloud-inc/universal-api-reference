# Bitskout: Extract QR Code from Document

Extracts QR code values from a document with Bitskout.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/extract-qr-code-from-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitskout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/extract-qr-code-from-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/extract-qr-code-from-document/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileUrl` | string | no | Direct download URL for the document that contains a QR code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "outputs": {
        "qrcode": "string",
        "RawJSON": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `outputs` | object | QR code extraction outputs |
| `outputs.qrcode` | string | QR code value |
| `outputs.RawJSON` | string | Raw JSON |

## Native endpoint

Through the native Bitskout API, this operation is `POST /actions/qrcodes` (base URL `https://api.bitskout.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-qr-code-from-document.md) for the provider-specific parameters and requirements.

