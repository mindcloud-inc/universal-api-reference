# Get Item with Extensiv 3PL Warehouse

Retrieves an item for a customer from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/customers/{customer_id}/items/{item_id}`
- **Base URL:** `{connection}`
- **Official documentation:** [Get Item](https://developer.3plcentral.com/#ce20abe5-3883-4de6-accd-9ea5c51baf0e)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customer_id` | path | `number` | yes | Extensiv customer identifier. |
| `item_id` | path | `number` | yes | Extensiv item identifier. |
