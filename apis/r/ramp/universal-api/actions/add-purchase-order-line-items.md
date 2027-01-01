# Ramp: Add Purchase Order Line Items



```
POST https://connect.mindcloud.co/v2/universal/apps/ramp/actions/add-purchase-order-line-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ramp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/add-purchase-order-line-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderId": "string",
    "lineItems[]": [
      {}
    ],
    "lineItems[].unitPrice": "string",
    "lineItems[].unitQuantity": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/add-purchase-order-line-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderId": "string",
      "lineItems[]": [{}],
      "lineItems[].unitPrice": "string",
      "lineItems[].unitQuantity": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderId` | string | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
| `lineItems[]` | array<object> | yes | Enter each line with its unit price and quantity. |
| `lineItems[].unitPrice` | string | yes | Enter the price per unit as a decimal string. |
| `lineItems[].unitQuantity` | string | yes | Enter the quantity as a decimal string. Fractional quantities are supported. |
| `lineItems[].description` | string | no | Describe the goods or services on this line. |
| `lineItems[].externalId` | string | no | Your identifier for this line. It must be unique within the order and cannot be changed later. |
| `lineItems[].startDate` | string | no | First spending date for this line in YYYY-MM-DD format. |
| `lineItems[].endDate` | string | no | Last spending date for this line in YYYY-MM-DD format. |
| `lineItems[].withholdingRate` | string | no | Overrides the order rate for this line. Enter a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `lineItems[].accountingFieldSelections[]` | array<object> | no | Code this line with accounting selections. Each selection needs a field external ID and either an option external ID or free form text. |
| `lineItems[].accountingFieldSelections[].fieldExternalId` | string | no | Required for each selection. Enter the accounting field ID from the external system. |
| `lineItems[].accountingFieldSelections[].fieldOptionExternalId` | string | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `lineItems[].accountingFieldSelections[].freeFormText` | string | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ramp API returns.

## Native endpoint

Through the native Ramp API, this operation is `POST purchase-orders/:purchaseOrderId/line-items` (base URL `https://{{credentials.environment}}/developer/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-purchase-order-line-items.md) for the provider-specific parameters and requirements.

