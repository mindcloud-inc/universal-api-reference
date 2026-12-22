# Get Order with Extensiv 3PL Warehouse

Retrieves an order from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/orders/:order_id`
- **Base URL:** `{connection}`
- **Official documentation:** [Get Order](https://developer.3plcentral.com/#b630ace1-e5ac-4d87-89fd-7139537d4222)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `number` | yes | Extensiv order identifier. |
| `detail` | query | `string` | no | Optional order detail level. |
| `itemdetail` | query | `string` | no | Optional order item detail level. |
