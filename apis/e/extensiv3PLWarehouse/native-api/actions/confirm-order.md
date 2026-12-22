# Confirm Order with Extensiv 3PL Warehouse

Confirms an order in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `POST`
- **Path:** `/orders/{order_id}/confirmer`
- **Base URL:** `{connection}`
- **Official documentation:** [Confirm Order](https://developer.3plcentral.com/#a6faa97d-f151-4bf6-a971-1d557a6a7727)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
