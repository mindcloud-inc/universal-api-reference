# Rillion Prime Pay: List Payment Images



```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-images/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Pay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-images/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paymentId": "string",
    "imageType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-images/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paymentId": "string",
      "imageType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentId` | string | yes | Payment ID to fetch images for. |
| `imageType` | list<string> | yes | Image type to return for the payment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "imageExtension": "string",
      "images": [
        {
          "imageName": "Ava Chen",
          "imageUrl": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `imageExtension` | string |  |
| `images[].imageName` | string |  |
| `images[].imageUrl` | string |  |

## Native endpoint

Through the native Rillion Prime Pay API, this operation is `GET /payment/images` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-images.md) for the provider-specific parameters and requirements.

