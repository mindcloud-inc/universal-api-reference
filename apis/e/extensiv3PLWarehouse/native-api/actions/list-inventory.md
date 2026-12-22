# List Inventory with Extensiv 3PL Warehouse

Retrieves inventory from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory`
- **Base URL:** `{connection}`
- **Official documentation:** [List Inventory](https://developer.3plcentral.com/#f00b82ce-9c3b-450b-b5f0-3f07eddde822)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
| `senameorvaluecontains` | query | `string` | no | Optional serial/name/value substring filter. |
