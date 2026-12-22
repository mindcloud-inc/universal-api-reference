# EasyPost: Buy Shipment

Purchases an existing shipment in EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/buy-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/buy-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "rate": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/buy-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "rate": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | EasyPost Shipment ID, beginning with shp_. |
| `rate` | object | yes | Selected EasyPost rate object or rate ID payload for buying the shipment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "mode": "string",
      "object": "string",
      "postageLabel": {},
      "selectedRate": {},
      "status": "string",
      "tracker": {},
      "trackingCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `mode` | string |  |
| `object` | string |  |
| `postageLabel` | object |  |
| `selectedRate` | object |  |
| `status` | string |  |
| `tracker` | object |  |
| `trackingCode` | string |  |

## Native endpoint

Through the native EasyPost API, this operation is `POST /shipments/:id/buy` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/buy-shipment.md) for the provider-specific parameters and requirements.

