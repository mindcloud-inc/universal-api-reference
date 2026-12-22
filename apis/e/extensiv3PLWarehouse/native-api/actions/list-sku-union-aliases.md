# List SKU Union Aliases with Extensiv 3PL Warehouse

Retrieves SKU union aliases for a customer from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/customers/{customer_id}/skusunionaliases`
- **Base URL:** `{connection}`
- **Official documentation:** [List SKU Union Aliases](https://developer.3plcentral.com/#46ca3aae-459b-48a9-8d90-c0d4c106f0d1)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customer_id` | path | `number` | yes | Extensiv customer identifier. |
| `contains` | query | `string` | no | Optional substring used to narrow SKU aliases. |
