# Fetch Purchase Order with Ramp

## Endpoint

- **Method:** `GET`
- **Path:** `purchase-orders/:purchaseOrderId`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [Fetch Purchase Order](https://docs.ramp.com/developer-api/v1/api/purchase-orders#get-developer-v1-purchase-orders-purchase-order-id)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `purchaseOrderId` | path | `string` | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
