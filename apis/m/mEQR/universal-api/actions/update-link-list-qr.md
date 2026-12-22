# ME-QR: Update Link List QR

Updates a link list QR code in ME-QR.

```
POST https://connect.mindcloud.co/v2/universal/apps/mEQR/actions/update-link-list-qr/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ME-QR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mEQR/actions/update-link-list-qr/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entryUID": "string",
    "qrFieldsData": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mEQR/actions/update-link-list-qr/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entryUID": "string",
      "qrFieldsData": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entryUID` | string | yes | ID or unique entry key for the QR code. |
| `qrFieldsData` | object | yes | Provider-defined payload object for this QR type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Ava Chen",
      "qrUrl": "https://example.com",
      "type": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `name` | string |  |
| `qrUrl` | string |  |
| `type` | number |  |
| `url` | string |  |

## Native endpoint

Through the native ME-QR API, this operation is `PUT /api/v2/qr/link-list/update/:entryUID` (base URL `https://me-qr.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-link-list-qr.md) for the provider-specific parameters and requirements.

