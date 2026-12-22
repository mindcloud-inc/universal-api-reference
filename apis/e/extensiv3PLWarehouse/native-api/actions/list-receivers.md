# List Receivers with Extensiv 3PL Warehouse

Retrieves receivers from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory/receivers/:receiverID`
- **Base URL:** `{connection}`
- **Official documentation:** [List Receivers](https://developer.3plcentral.com/#602fbc4b-4721-418d-8ee5-21166652d97a)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
| `detail` | query | `string` | no | Optional receiver detail level. |
| `itemDetail` | query | `string` | no | Optional receiver item detail level. |
| `purchaseOrderId` | query | `number` | no | Optional purchase order identifier. |
| `receiverType` | query | `number` | no | Optional receiver type selector. |
| `receiverID` | path | `string` | no | — |
