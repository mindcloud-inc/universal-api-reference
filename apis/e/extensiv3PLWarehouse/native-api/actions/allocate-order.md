# Allocate Order with Extensiv 3PL Warehouse

Allocates an order in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `PUT`
- **Path:** `/orders/{order_id}/allocator`
- **Base URL:** `{connection}`
- **Official documentation:** [Allocate Order](https://developer.3plcentral.com/#351d84f9-b052-4ce1-bb8c-81b056718fb7)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
