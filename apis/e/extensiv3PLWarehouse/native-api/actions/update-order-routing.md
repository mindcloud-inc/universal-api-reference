# Update Order Routing with Extensiv 3PL Warehouse

Updates routing details for an order in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `PUT`
- **Path:** `/orders/:order_id/routing`
- **Base URL:** `{connection}`
- **Official documentation:** [Update Order Routing](https://developer.3plcentral.com/#2d829663-69bd-41dd-bddc-1a15930e0999)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `list<number>` | yes | Extensiv order identifier. |
| `If-Match` | query | `string` | yes | Current routing ETag from the corresponding GET request, used for optimistic concurrency. |
| `isCod` | body | `boolean` | no | Whether the shipment uses cash on delivery. |
| `isInsurance` | body | `boolean` | no | Whether the shipment is insured. |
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
| `doorNumber` | body | `string` | no | Warehouse door number. |
| `pickupDate` | body | `date` | no | Scheduled pickup date and time. |
| `notes` | body | `string` | no | Routing notes. |
| `numUnits1` | body | `number` | no | Primary unit quantity. |
| `numUnits1TypeId` | body | `number` | no | Primary unit type identifier. |
| `numUnits2` | body | `number` | no | Secondary unit quantity. |
| `numUnits2TypeId` | body | `number` | no | Secondary unit type identifier. |
| `totalWeight` | body | `number` | no | Total shipment weight. |
| `totalVolume` | body | `number` | no | Total shipment volume. |
