# Extensiv 3PL Warehouse: Update Order Billing Details



```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-billing-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-billing-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1,
    "If-Match": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-billing-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1,
      "If-Match": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | list<number> | yes | Extensiv order identifier. |
| `If-Match` | string | yes | Current order ETag from the corresponding GET request, used for optimistic concurrency. |
| `referenceNum` | string | no | Order reference number. |
| `notes` | string | no | Order notes. |
| `numUnits1` | number | no | Primary unit quantity. |
| `totalWeight` | number | no | Total order weight. |
| `totalVolume` | number | no | Total order volume. |
| `billingCode` | string | no | Order billing code. |
| `addFreightToCod` | boolean | no | Whether freight should be added to cash on delivery. |
| `upsIsResidential` | boolean | no | Whether the UPS destination is residential. |
| `shippingNotes` | string | no | Carrier-specific shipping instructions. |
| `fulfillInvInfo` | object | no | Fulfillment invoice information object. |
| `routingInfo` | object | no | Order shipping and routing information. |
| `routingInfo.isCod` | boolean | no | Whether the shipment uses cash on delivery. |
| `poNum` | string | no |  |
| `routingInfo.isInsurance` | boolean | no | Whether the shipment is insured. |
| `routingInfo.requiresDeliveryConf` | boolean | no | Whether delivery confirmation is required. |
| `routingInfo.requiresReturnReceipt` | boolean | no | Whether a return receipt is required. |
| `routingInfo.scacCode` | string | no | Standard Carrier Alpha Code. |
| `routingInfo.carrier` | string | no | Carrier name. |
| `routingInfo.mode` | string | no | Carrier service mode. |
| `routingInfo.account` | string | no | Carrier account. |
| `routingInfo.loadNumber` | string | no | Shipment load number. |
| `routingInfo.billOfLading` | string | no | Shipment bill of lading. |
| `routingInfo.trackingNumber` | string | no | Shipment tracking number. |
| `routingInfo.trailerNumber` | string | no | Shipment trailer number. |
| `routingInfo.sealNumber` | string | no | Shipment seal number. |
| `billing` | object | no | Order billing object. |
| `routingInfo.doorNumber` | string | no | Warehouse door number. |
| `routingInfo.pickupDate` | date | no | Scheduled pickup date and time. |
| `billing.billingCharges[]` | array<object> | no | Billing charge entries. |
| `billing.billingCharges[].chargeType` | list<number> | no | Extensiv billing charge type. One of: `1`, `2`, `3`, `4`, `5`, `6`. |
| `billing.billingCharges[].subtotal` | number | no | Charge subtotal. |
| `billing.billingCharges[].details[]` | array<object> | no | Billing charge detail entries. |
| `billing.billingCharges[].details[].warehouseTransactionPriceCalcId` | number | no | Existing warehouse transaction price calculation identifier. |
| `billing.billingCharges[].details[].numUnits` | number | no | Number of billed units. |
| `billing.billingCharges[].details[].chargeLabel` | string | no | Billing charge label. |
| `billing.billingCharges[].details[].unitDescription` | string | no | Billing unit description. |
| `billing.billingCharges[].details[].chargePerUnit` | number | no | Charge amount per unit. |
| `billing.billingCharges[].details[].glAcctNum` | string | no | General ledger account number. |
| `billing.billingCharges[].details[].sku` | string | no | SKU associated with the charge. |
| `billing.billingCharges[].details[].ptItem` | string | no | Price table item. |
| `billing.billingCharges[].details[].ptItemDescription` | string | no | Price table item description. |
| `billing.billingCharges[].details[].ptArAcct` | string | no | Price table accounts-receivable account. |
| `billing.billingCharges[].details[].systemGenerated` | boolean | no | Whether the charge detail was system generated. |
| `billing.billingCharges[].details[].taxCode` | string | no | Tax code for the charge detail. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recalcAutoCharges` | boolean | no | Whether Extensiv should recalculate automatic charges after saving. Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Extensiv 3PL Warehouse API returns.

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /orders/:order_id` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-order-billing-details.md) for the provider-specific parameters and requirements.

