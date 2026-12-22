# Get Receiver with Extensiv 3PL Warehouse

Retrieves a receiver from Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `GET`
- **Path:** `/inventory/receivers/{receiver_id}`
- **Base URL:** `{connection}`
- **Official documentation:** [Get Receiver](https://developer.3plcentral.com/#8f070402-e181-4148-850c-f3e4e00eea37)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `receiver_id` | path | `number` | yes | Extensiv receiver transaction identifier. |
| `detail` | query | `string` | no | Optional receiver detail level. |
| `itemdetail` | query | `string` | no | Optional receiver item detail level. |
