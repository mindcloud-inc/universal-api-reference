# List Stock Summaries with Extensiv 3PL Warehouse

Retrieves stock summaries from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory/stocksummaries`
- **Base URL:** `{connection}`
- **Official documentation:** [List Stock Summaries](https://developer.3plcentral.com/#dfcd2ea4-4ae4-452c-8aa4-198fed32d926)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
