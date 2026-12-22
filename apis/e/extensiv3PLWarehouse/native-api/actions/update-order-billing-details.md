# Update Order Billing Details with Extensiv 3PL Warehouse

## Endpoint

- **Method:** `PUT`
- **Path:** `/orders/:order_id`
- **Base URL:** `{connection}`
- **Official documentation:** [Update Order Billing Details](https://developer.3plcentral.com/#1690be7c-fddb-4859-9d97-70b6cabc7df9)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `list<number>` | yes | Extensiv order identifier. |
| `If-Match` | body | `string` | yes | Current order ETag from the corresponding GET request, used for optimistic concurrency. |
| `recalcautocharges` | query | `boolean` | no | Whether Extensiv should recalculate automatic charges after saving. |
| `referenceNum` | body | `string` | no | Order reference number. |
| `notes` | body | `string` | no | Order notes. |
| `numUnits1` | body | `number` | no | Primary unit quantity. |
| `totalWeight` | body | `number` | no | Total order weight. |
| `totalVolume` | body | `number` | no | Total order volume. |
| `billingCode` | body | `string` | no | Order billing code. |
| `addFreightToCod` | body | `boolean` | no | Whether freight should be added to cash on delivery. |
| `upsIsResidential` | body | `boolean` | no | Whether the UPS destination is residential. |
| `shippingNotes` | body | `string` | no | Carrier-specific shipping instructions. |
| `fulfillInvInfo` | body | `object` | no | Fulfillment invoice information object. |
| `routingInfo` | body | `object` | no | Order shipping and routing information. |
| `isCod` | body | `boolean` | no | Whether the shipment uses cash on delivery. |
| `isInsurance` | body | `boolean` | no | Whether the shipment is insured. |
| `poNum` | body | `string` | no | — |
| `requiresDeliveryConf` | body | `boolean` | no | Whether delivery confirmation is required. |
| `requiresReturnReceipt` | body | `boolean` | no | Whether a return receipt is required. |
| `scacCode` | body | `string` | no | Standard Carrier Alpha Code. |
| `carrier` | body | `string` | no | Carrier name. |
| `mode` | body | `string` | no | Carrier service mode. |
| `account` | body | `string` | no | Carrier account. |
| `loadNumber` | body | `string` | no | Shipment load number. |
| `billOfLading` | body | `string` | no | Shipment bill of lading. |
| `trackingNumber` | body | `string` | no | Shipment tracking number. |
| `trailerNumber` | body | `string` | no | Shipment trailer number. |
| `sealNumber` | body | `string` | no | Shipment seal number. |
| `billing` | body | `object` | no | Order billing object. |
| `doorNumber` | body | `string` | no | Warehouse door number. |
| `pickupDate` | body | `date` | no | Scheduled pickup date and time. |
| `billingCharges[]` | body | `array<object>` | no | Billing charge entries. |
| `chargeType` | body | `list<number>` | no | Extensiv billing charge type. Accepted values: `1`, `2`, `3`, `4`, `5`, `6`. |
| `subtotal` | body | `number` | no | Charge subtotal. |
| `details[]` | body | `array<object>` | no | Billing charge detail entries. |
| `warehouseTransactionPriceCalcId` | body | `number` | no | Existing warehouse transaction price calculation identifier. |
| `numUnits` | body | `number` | no | Number of billed units. |
| `chargeLabel` | body | `string` | no | Billing charge label. |
| `unitDescription` | body | `string` | no | Billing unit description. |
| `chargePerUnit` | body | `number` | no | Charge amount per unit. |
| `glAcctNum` | body | `string` | no | General ledger account number. |
| `sku` | body | `string` | no | SKU associated with the charge. |
| `ptItem` | body | `string` | no | Price table item. |
| `ptItemDescription` | body | `string` | no | Price table item description. |
| `ptArAcct` | body | `string` | no | Price table accounts-receivable account. |
| `systemGenerated` | body | `boolean` | no | Whether the charge detail was system generated. |
| `taxCode` | body | `string` | no | Tax code for the charge detail. |
