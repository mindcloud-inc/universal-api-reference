# Archive Purchase Order with Ramp

## Endpoint

- **Method:** `POST`
- **Path:** `purchase-orders/:purchaseOrderId/archive`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [Archive Purchase Order](https://docs.ramp.com/developer-api/v1/api/purchase-orders#post-developer-v1-purchase-orders-purchase-order-id-archive)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `purchaseOrderId` | path | `string` | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
| `archived_reason` | body | `string` | no | Optional reason for archiving this order. |
