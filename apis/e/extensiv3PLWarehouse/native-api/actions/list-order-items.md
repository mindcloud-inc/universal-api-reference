# List Order Items with Extensiv 3PL Warehouse

Retrieves order Items from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/orders/:orderID/items`
- **Base URL:** `{connection}`
- **Official documentation:** [List Order Items](https://developer.3plcentral.com/#34586810-c20c-410d-9295-9ae07aa10c54)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `detail` | query | `string` | no | Optional order detail level. |
| `validateoveralloc` | query | `string` | no | — |
| `orderID` | path | `string` | yes | — |
