# List Adjustments with Extensiv 3PL Warehouse

Retrieves adjustments from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory/adjustments`
- **Base URL:** `{connection}`
- **Official documentation:** [List Adjustments](https://developer.3plcentral.com/#de6751d2-525e-4a26-86c7-737b6039765a)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
