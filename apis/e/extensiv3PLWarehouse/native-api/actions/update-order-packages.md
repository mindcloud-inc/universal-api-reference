# Update Order Packages with Extensiv 3PL Warehouse

Updates packages for an order in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `PUT`
- **Path:** `/orders/:order_id/packages`
- **Base URL:** `{connection}`
- **Official documentation:** [Update Order Packages](https://developer.3plcentral.com/#cec04b99-9e80-44e2-9715-42fc8019da00)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `list<number>` | yes | Extensiv order identifier. |
| `If-Match` | query | `string` | yes | Current package ETag from the corresponding GET request, used for optimistic concurrency. |
| `deleteAllContents` | query | `boolean` | no | Whether Extensiv should delete existing package contents before applying the submitted package data. |
| `calculateWeight` | query | `boolean` | no | Whether Extensiv should calculate package weight. |
| `calculateDims` | query | `boolean` | no | Whether Extensiv should calculate package dimensions. |
| `resourceList[]` | body | `array<object>` | yes | Complete list of package records to update. |
| `packageId` | body | `number` | no | Existing package identifier. |
| `packageTypeId` | body | `number` | no | Package type identifier. |
| `length` | body | `number` | no | Package length in the facility measurement system. |
| `width` | body | `number` | no | Package width in the facility measurement system. |
| `height` | body | `number` | no | Package height in the facility measurement system. |
| `weight` | body | `number` | no | Package weight in the facility measurement system. |
| `codAmount` | body | `number` | no | Cash-on-delivery amount. |
| `insuredAmount` | body | `number` | no | Insured amount. |
| `TrackingNumber` | body | `string` | no | Package tracking number. |
| `createDate` | body | `date` | no | Package creation timestamp. |
| `packagecontents[]` | body | `array<object>` | no | Contents assigned to the package. |
| `packageContentId` | body | `number` | no | Existing package-content identifier. |
| `packageId` | body | `number` | no | Parent package identifier. |
| `orderItemId` | body | `number` | no | Order item identifier. |
| `receiveItemId` | body | `number` | no | Receive item identifier. |
| `orderItemPickExceptionId` | body | `number` | no | Optional order item pick exception identifier. |
| `qty` | body | `number` | no | Quantity assigned to the package. |
| `lotNumber` | body | `string` | no | Lot number. |
| `serialNumber` | body | `string` | no | Serial number. |
| `createDate` | body | `date` | no | Package-content creation timestamp. |
| `serialNumbers[]` | body | `array<string>` | no | Serial numbers assigned to the package content. |
