# Geral: Get QR Code

Retrieves a QR code from Geral by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-qr-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-qr-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "qrCodeId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-qr-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "qrCodeId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `qrCodeId` | number | yes | The QR code ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datetime": "2026-05-07T12:00:00.000Z",
      "embedded_data": "string",
      "id": 1,
      "last_datetime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "qr_code": "https://example.com",
      "qr_code_background": "https://example.com",
      "qr_code_logo": "https://example.com",
      "settings": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datetime` | date | Creation timestamp. |
| `embedded_data` | string | Data embedded in the QR code. |
| `id` | number | QR code ID. |
| `last_datetime` | date | Last update timestamp. |
| `name` | string | QR code name. |
| `qr_code` | string | QR code image URL. |
| `qr_code_background` | string | QR code background URL. |
| `qr_code_logo` | string | QR code logo URL. |
| `settings` | object | QR code settings. |
| `type` | string | QR code type. |

## Native endpoint

Through the native Geral API, this operation is `GET /qr-codes/:qr_code_id` (base URL `https://ger.al/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-qr-code.md) for the provider-specific parameters and requirements.

