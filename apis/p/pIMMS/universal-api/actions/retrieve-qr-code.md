# PIMMS: Retrieve QR Code

Retrieves a QR code image from PIMMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/pIMMS/actions/retrieve-qr-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PIMMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pIMMS/actions/retrieve-qr-code/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pIMMS/actions/retrieve-qr-code/run', {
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
| `url` | string | yes | The URL to generate a QR code for. |
| `logo` | string | no | The logo to include in the QR code. Can only be used with a paid plan on PiMMs |
| `size` | number | no | The size of the QR code in pixels. Defaults to `600` if not provided. |
| `level` | string | no | The level of error correction to use for the QR code. Defaults to `L` if not provided. |
| `fgColor` | string | no | The foreground color of the QR code in hex format. Defaults to `#000000` if not provided. |
| `bgColor` | string | no | The background color of the QR code in hex format. Defaults to `#ffffff` if not provided. |
| `hideLogo` | boolean | no | Whether to hide the logo in the QR code. Can only be used with a paid plan on PiMMs. |
| `margin` | number | no | The size of the margin around the QR code. Defaults to 2 if not provided. |
| `includeMargin` | boolean | no | DEPRECATED: Margin is included by default. Use the `margin` prop to customize the margin size. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Raw PNG bytes surfaced as an array of numbers. |
| `type` | string | Node-style buffer discriminator returned for the raw PNG response. |

## Native endpoint

Through the native PIMMS API, this operation is `GET /qr` (base URL `https://api.pimms.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-qr-code.md) for the provider-specific parameters and requirements.

