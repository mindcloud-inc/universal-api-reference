# Activate Item with Extensiv 3PL Warehouse

Activates an item in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `PUT`
- **Path:** `/customers/{customer_id}/items/{item_id}/activator`
- **Base URL:** `{connection}`
- **Official documentation:** [Activate Item](https://developer.3plcentral.com/#147cf0f8-52f8-4cc9-bd17-1f3038af55ce)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customer_id` | path | `number` | yes | Extensiv customer identifier. |
| `item_id` | path | `number` | yes | Extensiv item identifier. |
| `activate` | query | `boolean` | yes | Whether to activate or deactivate the item. |
