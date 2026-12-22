# List Items with Extensiv 3PL Warehouse

Retrieves items for a customer from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/customers/:customer_id/items`
- **Base URL:** `{connection}`
- **Official documentation:** [List Items](https://developer.3plcentral.com/#08fca3bb-ec7b-4cb9-8922-4a60f88fbebd)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customer_id` | path | `number` | yes | Extensiv customer identifier. |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
| `kitInclusion` | query | `string` | no | Optional kit inclusion mode from the Extensiv items endpoint. |
| `storageRateInclusion` | query | `string` | no | Optional storage-rate inclusion mode from the Extensiv items endpoint. |
