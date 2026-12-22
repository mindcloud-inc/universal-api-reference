# ShipWise: Query Shipments

Finds shipments in ShipWise by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipWise/actions/query-shipments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ShipWise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipWise/actions/query-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipWise/actions/query-shipments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `department` | string | no | Optional department criterion for shipment queries. Example: `Retail`. |
| `shippingProfileId` | string | no | Optional shipping profile ID criterion for shipment queries. Example: `123`. |
| `marketIds` | string | no | Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "department": "string",
      "id": "string",
      "shipDate": "2026-05-07T12:00:00.000Z",
      "shippingProfileId": "string",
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
| `department` | string | Department query/result field when returned. |
| `id` | string | Shipment identifier. |
| `shipDate` | date | Shipment date. |
| `shippingProfileId` | string | Shipping profile identifier when returned. |
| `statusName` | string | Shipment status. |
| `trackingNumber` | string | Carrier tracking number. |

## Native endpoint

Through the native ShipWise API, this operation is `POST /api/v1/Ship/Query` (base URL `https://api.shipwise.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-shipments.md) for the provider-specific parameters and requirements.

