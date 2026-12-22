# XPS Ship: Retrieve Shipping Label

Retrieves a shipping label from XPS Ship.

```
POST https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/retrieve-shipping-label/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XPS Ship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/retrieve-shipping-label/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookNumber": "string",
    "labelImageFormat": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/retrieve-shipping-label/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookNumber": "string",
      "labelImageFormat": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookNumber` | string | yes | XPS Ship shipment book number. |
| `labelImageFormat` | string | yes | Requested label format, PDF or PNG. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "base64Images": [
        "string"
      ],
      "labelImageFormat": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base64Images` | array<string> |  |
| `labelImageFormat` | string |  |

## Native endpoint

Through the native XPS Ship API, this operation is `GET /restapi/v1/customers/:customerId/shipments/:bookNumber/label/:labelImageFormat` (base URL `https://xpsshipper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-shipping-label.md) for the provider-specific parameters and requirements.

