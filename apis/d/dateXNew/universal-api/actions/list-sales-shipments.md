# DateX: List Sales Shipments



```
POST https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-sales-shipments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DateX `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-sales-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateXNew/actions/list-sales-shipments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters.orderLookup` | string | no | Sales order lookup filter. |
| `filters.lookup` | string | no | Shipment lookup filter. |
| `filters.carrier` | string | no | Carrier filter. |
| `excludeTransmitted` | boolean | no | Exclude transmitted shipments. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "carrierService": "string",
      "createdOn": "string",
      "lookup": "string",
      "orderLookup": "string",
      "owner": "string",
      "project": "string",
      "shipmentId": 1,
      "shippedContents": [
        {}
      ],
      "shippedOn": "string",
      "shippingContainers": [
        {}
      ],
      "status": "string",
      "trackingIdentifier": "string",
      "warehouse": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `carrierService` | string |  |
| `createdOn` | string |  |
| `lookup` | string |  |
| `orderLookup` | string |  |
| `owner` | string |  |
| `project` | string |  |
| `shipmentId` | number |  |
| `shippedContents` | array<object> |  |
| `shippedOn` | string |  |
| `shippingContainers` | array<object> |  |
| `status` | string |  |
| `trackingIdentifier` | string |  |
| `warehouse` | string |  |

## Native endpoint

Through the native DateX API, this operation is `POST sales_orders/shipments/get` (base URL `https://{{credentials.environment}}.wavelength.host/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sales-shipments.md) for the provider-specific parameters and requirements.

