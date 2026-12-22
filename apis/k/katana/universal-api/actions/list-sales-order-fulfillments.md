# Katana: List Sales Order Fulfillments

Lists sales order fulfillments in Katana.

```
POST https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-sales-order-fulfillments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Katana `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-sales-order-fulfillments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-sales-order-fulfillments/run', {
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
| `salesOrderId` | number | no | Filters sales order fulfillments by a sales order id |
| `pickedDateMin` | string | no | Filters sales order fulfillments by a picked date min |
| `trackingNumber` | string | no | Filters sales order fulfillments by a tracking number |
| `trackingUrl` | string | no | Filters sales order fulfillments by a tracking url |
| `trackingCarrier` | string | no | Filters sales order fulfillments by a tracking carrier |
| `trackingMethod` | string | no | Filters sales order fulfillments by a tracking method |
| `status` | string | no | Filters sales order fulfillments by a status |
| `includeDeleted` | boolean | no | Soft-deleted data is excluded from result set by default. Set to true to include it. |
| `createdAtMin` | string | no | Minimum value for created_at range. Must be compatible with ISO 8601 format |
| `createdAtMax` | string | no | Maximum value for created_at range. Must be compatible with ISO 8601 format |
| `updatedAtMin` | string | no | Minimum value for updated_at range. Must be compatible with ISO 8601 format |
| `updatedAtMax` | string | no | Maximum value for updated_at range. Must be compatible with ISO 8601 format |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversionDate": "string",
      "conversionRate": 1,
      "id": 1,
      "invoiceStatus": "string",
      "packerId": 1,
      "pickedDate": "string",
      "salesOrderFulfillmentRows": [
        {
          "batchTransactions": [
            {
              "batchId": 1,
              "quantity": 1
            }
          ],
          "id": 1,
          "quantity": 1,
          "salesOrderRowId": 1,
          "serialNumbers": [
            1
          ]
        }
      ],
      "salesOrderId": 1,
      "status": "string",
      "trackingCarrier": "string",
      "trackingMethod": "string",
      "trackingNumber": "string",
      "trackingUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversionDate` | string |  |
| `conversionRate` | number |  |
| `id` | number |  |
| `invoiceStatus` | string |  |
| `packerId` | number |  |
| `pickedDate` | string |  |
| `salesOrderFulfillmentRows` | array<object> |  |
| `salesOrderFulfillmentRows[].batchTransactions` | array<object> |  |
| `salesOrderFulfillmentRows[].batchTransactions[].batchId` | number |  |
| `salesOrderFulfillmentRows[].batchTransactions[].quantity` | number |  |
| `salesOrderFulfillmentRows[].id` | number |  |
| `salesOrderFulfillmentRows[].quantity` | number |  |
| `salesOrderFulfillmentRows[].salesOrderRowId` | number |  |
| `salesOrderFulfillmentRows[].serialNumbers` | array<number> |  |
| `salesOrderId` | number |  |
| `status` | string |  |
| `trackingCarrier` | string |  |
| `trackingMethod` | string |  |
| `trackingNumber` | string |  |
| `trackingUrl` | string |  |

## Native endpoint

Through the native Katana API, this operation is `GET /sales_order_fulfillments` (base URL `https://api.katanamrp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sales-order-fulfillments.md) for the provider-specific parameters and requirements.

