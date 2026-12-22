# List Purchase Orders with Extensiv 3PL Warehouse

Retrieves purchase orders from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory/pos`
- **Base URL:** `{connection}`
- **Official documentation:** [List Purchase Orders](https://developer.3plcentral.com/#26debcb8-ce01-4979-9ae8-842ab7e82c7f)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
