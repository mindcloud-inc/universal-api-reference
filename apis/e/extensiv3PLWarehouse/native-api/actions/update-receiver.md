# Update Receiver with Extensiv 3PL Warehouse

Updates an existing receiver in Extensiv 3PL Warehouse.

## Endpoint

- **Method:** `PUT`
- **Path:** `/inventory/receivers/{receiver_id}`
- **Base URL:** `{connection}`
- **Official documentation:** [Update Receiver](https://developer.3plcentral.com/#ec53ef22-dd93-4654-8933-a00b05cbfb50)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `receiver_id` | path | `number` | yes | Extensiv receiver transaction identifier. |
| `detail` | query | `string` | no | Optional receiver detail level. |
| `itemdetail` | query | `string` | no | Optional receiver item detail level. |
