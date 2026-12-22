# List Orders with Extensiv 3PL Warehouse

Retrieves orders from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/orders`
- **Base URL:** `{connection}`
- **Official documentation:** [List Orders](https://developer.3plcentral.com/#34586810-c20c-410d-9295-9ae07aa10c54)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
| `detail` | query | `string` | no | Optional order detail level. |
| `itemdetail` | query | `string` | no | Optional order item detail level. |
| `markforlistid` | query | `number` | no | Optional mark-for list identifier. |
| `skulist` | query | `string` | no | Optional comma-separated SKU list. |
| `skucontains` | query | `string` | no | Optional SKU substring filter. |
