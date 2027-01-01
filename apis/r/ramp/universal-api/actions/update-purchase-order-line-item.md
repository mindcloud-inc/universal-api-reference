# Ramp: Update Purchase Order Line Item



```
POST https://connect.mindcloud.co/v2/universal/apps/ramp/actions/update-purchase-order-line-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ramp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ramp/actions/update-purchase-order-line-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderId": "string",
    "lineItemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ramp/actions/update-purchase-order-line-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderId": "string",
      "lineItemId": "string"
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
| `lineItemId` | string | yes | Ramp ID of the line belonging to this purchase order. |
| `unitPrice` | string | no | Enter the price per unit as a decimal string. |
| `unitQuantity` | string | no | Enter the quantity as a decimal string. Fractional quantities are supported. |
| `description` | string | no | Describe the goods or services on this line. |
| `startDate` | string | no | First spending date for this line in YYYY-MM-DD format. |
| `endDate` | string | no | Last spending date for this line in YYYY-MM-DD format. |
| `withholdingRate` | string | no | Overrides the order rate for this line. Enter a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `accountingFieldSelections[]` | array<object> | no | Replaces all selections. Include the field external ID and an option external ID or free form text for each entry. |
| `accountingFieldSelections[].fieldExternalId` | string | no | Required for each selection. Enter the accounting field ID from the external system. |
| `accountingFieldSelections[].fieldOptionExternalId` | string | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `accountingFieldSelections[].freeFormText` | string | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ramp API returns.

## Native endpoint

Through the native Ramp API, this operation is `PATCH purchase-orders/:purchaseOrderId/line-items/:lineItemId` (base URL `https://{{credentials.environment}}/developer/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-purchase-order-line-item.md) for the provider-specific parameters and requirements.

