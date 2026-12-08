# Get All Orders with Xcelerator

Get all orders for a given date range (max 7 days)

## Endpoint

- **Method:** `GET`
- **Path:** `v4/Order/GetAllOrders`
- **Base URL:** `{baseURL}/Axis/`
- **Official documentation:** [Get All Orders](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetAllOrders)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `fromDate` | query | `date` | yes |
| `toDate` | query | `date` | yes |
| `queryDate` | query | `list` | no |
