# Get Order Fulfillment Inventory with Extensiv 3PL Warehouse

Retrieves fulfillment inventory for an order from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/orders/:order_id/fulfillinv`
- **Base URL:** `{connection}`
- **Official documentation:** [Get Order Fulfillment Inventory](https://developer.3plcentral.com/#01b3920e-ce49-4293-a941-4d31d1b3ec18)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
