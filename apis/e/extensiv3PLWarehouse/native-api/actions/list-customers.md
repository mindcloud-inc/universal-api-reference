# List Customers with Extensiv 3PL Warehouse

Retrieves customers from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/customers`
- **Base URL:** `{connection}`
- **Official documentation:** [List Customers](https://developer.3plcentral.com/#144b4e72-c081-4d61-8c8b-12dc7177d4b9)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `facilityid` | query | `number` | no | Optional facility identifier used to limit the customer list. |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
