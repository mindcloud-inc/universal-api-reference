# Cancel Order with Extensiv 3PL Warehouse

Cancels an order in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `POST`
- **Path:** `/orders/{order_id}/canceler`
- **Base URL:** `{connection}`
- **Official documentation:** [Cancel Order](https://developer.3plcentral.com/#c2536c33-2927-4b11-a5b0-cbb2945a3a34)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
