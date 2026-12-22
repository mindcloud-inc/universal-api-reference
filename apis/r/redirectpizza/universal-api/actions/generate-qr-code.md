# redirect.pizza: Generate QR Code



```
POST https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/generate-qr-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a redirect.pizza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/generate-qr-code/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/generate-qr-code/run', {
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
| `url` | string | yes | URL to encode into the QR code. |
| `format` | string | no | Output format. redirect.pizza documents png, svg, eps, and json with json as the default. Default: `json`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "destination": "string",
      "filename": "Ava Chen",
      "image": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `destination` | string |  |
| `filename` | string |  |
| `image` | string |  |
| `url` | string |  |

## Native endpoint

Through the native redirect.pizza API, this operation is `GET /api/v1/qr` (base URL `https://redirect.pizza`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-qr-code.md) for the provider-specific parameters and requirements.

