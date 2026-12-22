# ShipWise: Get Shipment

Retrieves a shipment from ShipWise.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipWise/actions/get-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShipWise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipWise/actions/get-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "123456"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipWise/actions/get-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "123456"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | ShipWise shipment ID. Example: `123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "packingElapsedTime": "string",
      "shipDate": "2026-05-07T12:00:00.000Z",
      "statusName": "Ava Chen",
      "trackingNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Shipment identifier. |
| `packingElapsedTime` | string | Packing elapsed time field documented for GET /api/v1/Ship/{id} responses. |
| `shipDate` | date | Shipment date. |
| `statusName` | string | Shipment status. |
| `trackingNumber` | string | Carrier tracking number. |

## Native endpoint

Through the native ShipWise API, this operation is `GET /api/v1/Ship/:id` (base URL `https://api.shipwise.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipment.md) for the provider-specific parameters and requirements.

