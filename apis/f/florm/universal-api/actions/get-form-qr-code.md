# Florm: Get Form QR Code

Retrieves a QR code for a Florm form.

```
POST https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-form-qr-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Florm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-form-qr-code/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/florm/actions/get-form-qr-code/run', {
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
| `url` | string | yes | Public form URL to encode into the QR code image. |
| `download` | boolean | no | Set true to force a downloadable QR code response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Binary PNG payload returned by Florm for the generated QR code. |

## Native endpoint

Through the native Florm API, this operation is `GET /v1/forms/qrcode` (base URL `https://api.florm.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-qr-code.md) for the provider-specific parameters and requirements.

