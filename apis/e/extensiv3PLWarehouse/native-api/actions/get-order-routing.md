# Get Order Routing with Extensiv 3PL Warehouse

Retrieves routing details for an order from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/orders/:order_id/routing`
- **Base URL:** `{connection}`
- **Official documentation:** [Get Order Routing](https://developer.3plcentral.com/#0e1f4912-0227-4c3b-b4f6-f26e128eab2a)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
