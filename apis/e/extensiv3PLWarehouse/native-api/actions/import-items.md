# Import Items with Extensiv 3PL Warehouse

Creates an item import job for a customer in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `POST`
- **Path:** `/customers/{customer_id}/itemimporter`
- **Base URL:** `{connection}`
- **Official documentation:** [Import Items](https://developer.3plcentral.com/#719cb0af-2862-470b-99ac-28176180a2e8)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customer_id` | path | `number` | yes | Extensiv customer identifier. |
| `isImperial` | query | `boolean` | no | Whether imported item dimensions and weights use imperial units. |
| `validateOnly` | query | `boolean` | no | Validate the import without committing item changes. |
