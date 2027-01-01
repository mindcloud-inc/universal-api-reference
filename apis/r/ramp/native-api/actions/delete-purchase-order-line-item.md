# Delete Purchase Order Line Item with Ramp

## Endpoint

- **Method:** `DELETE`
- **Path:** `purchase-orders/:purchaseOrderId/line-items/:lineItemId`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [Delete Purchase Order Line Item](https://docs.ramp.com/developer-api/v1/api/purchase-orders#delete-developer-v1-purchase-orders-purchase-order-id-line-items-line-item-id)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `purchaseOrderId` | path | `string` | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
| `lineItemId` | path | `string` | yes | Ramp ID of the line belonging to this purchase order. |
