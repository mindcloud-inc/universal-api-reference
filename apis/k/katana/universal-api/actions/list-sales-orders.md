# Katana: List Sales Orders

Lists sales orders in your Katana account.

```
POST https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-sales-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Katana `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-sales-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/katana/actions/list-sales-orders/run', {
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
| `ids[]` | array<number> | no | Filters sales orders by an array of IDs |
| `orderNo` | string | no | Filters sales orders by an order number |
| `source` | string | no | Filters sales orders by a creation source |
| `locationId` | number | no | Filters sales orders by location |
| `customerId` | number | no | Filters sales orders by customer |
| `status` | string | no | Filters sales orders by a status |
| `currency` | string | no | Filters sales orders by currency |
| `invoicingStatus` | string | no | Filters sales orders by an invoicing status |
| `productAvailability` | string | no | Filters sales orders by product availability |
| `ingredientAvailability` | string | no | Filters sales orders by ingredient availability |
| `productionStatus` | string | no | Filters sales orders by production status |
| `ecommerceOrderType` | string | no | Filters sales orders by an e-commerce order type |
| `ecommerceStoreName` | string | no | Filters sales orders by an e-commerce store name |
| `ecommerceOrderId` | string | no | Filters sales orders by an e-commerce order id |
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
      "additionalInfo": "string",
      "addresses": [
        {
          "city": "string",
          "company": "string",
          "country": "string",
          "createdAt": "string",
          "entityType": "string",
          "firstName": "Ava",
          "id": 1,
          "lastName": "Chen",
          "line1": "string",
          "line2": "string",
          "phone": "string",
          "salesOrderId": 1,
          "state": "string",
          "updatedAt": "string",
          "zip": "string"
        }
      ],
      "billingAddressId": 1,
      "conversionDate": "string",
      "conversionRate": 1,
      "createdAt": "string",
      "currency": "string",
      "customerId": 1,
      "customerRef": "string",
      "deliveryDate": "string",
      "ecommerceOrderId": "string",
      "ecommerceOrderType": "string",
      "ecommerceStoreName": "Ava Chen",
      "id": 1,
      "ingredientAvailability": "string",
      "ingredientExpectedDate": "string",
      "invoicingStatus": "string",
      "locationId": 1,
      "orderCreatedDate": "string",
      "orderNo": "string",
      "pickedDate": "string",
      "productAvailability": "string",
      "productExpectedDate": "string",
      "productionStatus": "string",
      "salesOrderRows": [
        {
          "attributes": [
            {
              "key": "string",
              "value": "string"
            }
          ],
          "batchTransactions": [
            {
              "batchId": 1,
              "quantity": 1
            }
          ],
          "conversionDate": "string",
          "conversionRate": 1,
          "createdAt": "string",
          "id": 1,
          "linkedManufacturingOrderId": 1,
          "locationId": 1,
          "pricePerUnit": 1,
          "pricePerUnitInBaseCurrency": 1,
          "productAvailability": "string",
          "productExpectedDate": "string",
          "quantity": 1,
          "salesOrderId": 1,
          "serialNumbers": [
            1
          ],
          "taxRateId": 1,
          "total": 1,
          "totalDiscount": "string",
          "totalInBaseCurrency": 1,
          "updatedAt": "string",
          "variantId": 1
        }
      ],
      "shippingAddressId": 1,
      "shippingFee": {
        "amount": "string",
        "description": "string",
        "id": 1,
        "salesOrderId": 1,
        "taxRateId": 1
      },
      "source": "string",
      "status": "string",
      "total": 1,
      "totalInBaseCurrency": 1,
      "trackingNumber": "string",
      "trackingNumberUrl": "https://example.com",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalInfo` | string |  |
| `addresses` | array<object> |  |
| `addresses[].city` | string |  |
| `addresses[].company` | string |  |
| `addresses[].country` | string |  |
| `addresses[].createdAt` | string |  |
| `addresses[].entityType` | string |  |
| `addresses[].firstName` | string |  |
| `addresses[].id` | number |  |
| `addresses[].lastName` | string |  |
| `addresses[].line1` | string |  |
| `addresses[].line2` | string |  |
| `addresses[].phone` | string |  |
| `addresses[].salesOrderId` | number |  |
| `addresses[].state` | string |  |
| `addresses[].updatedAt` | string |  |
| `addresses[].zip` | string |  |
| `billingAddressId` | number |  |
| `conversionDate` | string |  |
| `conversionRate` | number |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `customerId` | number |  |
| `customerRef` | string |  |
| `deliveryDate` | string |  |
| `ecommerceOrderId` | string |  |
| `ecommerceOrderType` | string |  |
| `ecommerceStoreName` | string |  |
| `id` | number |  |
| `ingredientAvailability` | string |  |
| `ingredientExpectedDate` | string |  |
| `invoicingStatus` | string |  |
| `locationId` | number |  |
| `orderCreatedDate` | string |  |
| `orderNo` | string |  |
| `pickedDate` | string |  |
| `productAvailability` | string |  |
| `productExpectedDate` | string |  |
| `productionStatus` | string |  |
| `salesOrderRows` | array<object> |  |
| `salesOrderRows[].attributes` | array<object> |  |
| `salesOrderRows[].attributes[].key` | string |  |
| `salesOrderRows[].attributes[].value` | string |  |
| `salesOrderRows[].batchTransactions` | array<object> |  |
| `salesOrderRows[].batchTransactions[].batchId` | number |  |
| `salesOrderRows[].batchTransactions[].quantity` | number |  |
| `salesOrderRows[].conversionDate` | string |  |
| `salesOrderRows[].conversionRate` | number |  |
| `salesOrderRows[].createdAt` | string |  |
| `salesOrderRows[].id` | number |  |
| `salesOrderRows[].linkedManufacturingOrderId` | number |  |
| `salesOrderRows[].locationId` | number |  |
| `salesOrderRows[].pricePerUnit` | number |  |
| `salesOrderRows[].pricePerUnitInBaseCurrency` | number |  |
| `salesOrderRows[].productAvailability` | string |  |
| `salesOrderRows[].productExpectedDate` | string |  |
| `salesOrderRows[].quantity` | number |  |
| `salesOrderRows[].salesOrderId` | number |  |
| `salesOrderRows[].serialNumbers` | array<number> |  |
| `salesOrderRows[].taxRateId` | number |  |
| `salesOrderRows[].total` | number |  |
| `salesOrderRows[].totalDiscount` | string |  |
| `salesOrderRows[].totalInBaseCurrency` | number |  |
| `salesOrderRows[].updatedAt` | string |  |
| `salesOrderRows[].variantId` | number |  |
| `shippingAddressId` | number |  |
| `shippingFee` | object |  |
| `shippingFee.amount` | string |  |
| `shippingFee.description` | string |  |
| `shippingFee.id` | number |  |
| `shippingFee.salesOrderId` | number |  |
| `shippingFee.taxRateId` | number |  |
| `source` | string |  |
| `status` | string |  |
| `total` | number |  |
| `totalInBaseCurrency` | number |  |
| `trackingNumber` | string |  |
| `trackingNumberUrl` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Katana API, this operation is `GET /sales_orders` (base URL `https://api.katanamrp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sales-orders.md) for the provider-specific parameters and requirements.

