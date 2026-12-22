# EasyPost: Get Shipment

Retrieves details for a shipment from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "mode": "string",
      "object": "string",
      "postageLabel": {},
      "rates": [
        {}
      ],
      "selectedRate": {},
      "status": "string",
      "tracker": {},
      "trackingCode": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp. |
| `id` | string | EasyPost Shipment ID. |
| `mode` | string | EasyPost mode. |
| `object` | string | EasyPost object type. |
| `postageLabel` | object | Shipment postage label. |
| `rates` | array<object> | Available shipment rates. |
| `selectedRate` | object | Purchased or selected rate. |
| `status` | string | Shipment status. |
| `tracker` | object | Associated tracker. |
| `trackingCode` | string | Shipment tracking code. |
| `updatedAt` | date | Last update timestamp. |

## Native endpoint

Through the native EasyPost API, this operation is `GET /shipments/:id` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipment.md) for the provider-specific parameters and requirements.

