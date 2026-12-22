# List Facilities with Extensiv 3PL Warehouse

Retrieves facilities from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/properties/facilities`
- **Base URL:** `{connection}`
- **Official documentation:** [List Facilities](https://developer.3plcentral.com/#f89752ec-2582-4df4-a4a8-5382a685f3c7)

## Capabilities

This operation supports [pagination](../README.md#pagination) and [sorting](../README.md#sorting).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `rql` | query | `string` | no | Optional Extensiv RQL expression for server-side filtering. |
| `customerId` | query | `number` | no | Optional customer identifier used to limit facilities. |
| `withDeactivateLinks` | query | `boolean` | no | Whether facility deactivate links should be included. |
