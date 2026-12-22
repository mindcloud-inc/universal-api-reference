# Get Order Packages with Extensiv 3PL Warehouse

Retrieves packages for an order from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/orders/:order_id/packages`
- **Base URL:** `{connection}`
- **Official documentation:** [Get Order Packages](https://developer.3plcentral.com/#f9f6a3e7-bd54-4e74-ad1e-ef5612e3aecc)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
