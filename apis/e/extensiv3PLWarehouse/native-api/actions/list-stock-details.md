# List Stock Details with Extensiv 3PL Warehouse

Retrieves stock details from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory/stockdetails`
- **Base URL:** `{connection}`
- **Official documentation:** [List Stock Details](https://developer.3plcentral.com/#55d0d008-b3c4-4cbc-9f19-49c8f0978b10)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customerid` | query | `number` | yes | Extensiv customer identifier. |
| `facilityid` | query | `number` | yes | Extensiv facility identifier. |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
| `orderitemid` | query | `number` | no | Optional order item identifier. |
| `senameorvaluecontains` | query | `string` | no | Optional serial/name/value substring filter. |
