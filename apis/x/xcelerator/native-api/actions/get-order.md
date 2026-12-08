# Get Order with Xcelerator

## Endpoint

- **Method:** `GET`
- **Path:** `v4/Order/GetOrders`
- **Base URL:** `{baseURL}/Axis/`
- **Official documentation:** [Get Order](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetOrders)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orderTrackingId` | query | `number<number>` | yes | — |
| `includeDeletedOrders` | query | `boolean` | no | Format: `toggle`. |
