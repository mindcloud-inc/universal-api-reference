# List Returns with Extensiv 3PL Warehouse

Retrieves returns from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory/receivers`
- **Base URL:** `{connection}`
- **Official documentation:** [List Returns](https://developer.3plcentral.com/#c1e83770-bc91-4a91-aaff-ebba1e27d136)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `purchaseOrderId` | query | `number` | no | Optional purchase order identifier. |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
| `detail` | query | `string` | no | Optional return detail level. |
| `itemDetail` | query | `string` | no | Optional return item detail level. |
