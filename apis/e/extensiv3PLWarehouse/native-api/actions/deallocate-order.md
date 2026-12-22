# Deallocate Order with Extensiv 3PL Warehouse

Deallocates an order in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `PUT`
- **Path:** `/orders/{order_id}/deallocator`
- **Base URL:** `{connection}`
- **Official documentation:** [Deallocate Order](https://developer.3plcentral.com/#0d12178e-36da-49ff-b0a1-97f7892e8b26)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
