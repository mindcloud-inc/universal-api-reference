# Qryptal: Download QR Code Image



```
POST https://connect.mindcloud.co/v2/universal/apps/qryptal/actions/download-qr-code-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Qryptal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qryptal/actions/download-qr-code-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "1097580178100010000601672116",
    "codeToken": "C02:rFKsq1dyUmJZZFNze1Jr..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qryptal/actions/download-qr-code-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "1097580178100010000601672116",
      "codeToken": "C02:rFKsq1dyUmJZZFNze1Jr..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | Unique Qryptal identifier returned when the QR code was created. Example: `1097580178100010000601672116`. |
| `codeToken` | string | yes | The code_token value returned by QR creation. Example: `C02:rFKsq1dyUmJZZFNze1Jr...`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bg` | number | no | Set to 0 to request a transparent background. Example: `0`. |
| `size` | number | no | Optional image size selector documented by Qryptal. Example: `4`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Qryptal API returns.

## Native endpoint

Through the native Qryptal API, this operation is `GET :uid/qr:uid.png` (base URL `https://api2test.qryptal.com/v2/Vqodes/v2/Vqodes/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-qr-code-image.md) for the provider-specific parameters and requirements.

