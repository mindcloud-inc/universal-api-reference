# Update Item with Extensiv 3PL Warehouse

Updates an existing item for a customer in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `PUT`
- **Path:** `/customers/{customer_id}/items/{item_id}`
- **Base URL:** `{connection}`
- **Official documentation:** [Update Item](https://developer.3plcentral.com/#a6b61ac6-a5d7-41f8-b795-d6022181f13a)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customer_id` | path | `number` | yes | Extensiv customer identifier. |
| `item_id` | path | `number` | yes | Extensiv item identifier. |
