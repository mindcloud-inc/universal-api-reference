# Get Completed Orders with Xcelerator

Get all completed orders

## Endpoint

- **Method:** `GET`
- **Path:** `v4/Order/GetCompletedOrders`
- **Base URL:** `{baseURL}/Axis/`
- **Official documentation:** [Get Completed Orders](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetCompletedOrders)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `fromDate` | query | `date` | yes |
| `toDate` | query | `date` | yes |
| `queryDate` | query | `list` | no |
| `includePackages` | query | `boolean` | no |
| `includeExtras` | query | `boolean` | no |
| `includeStatusCodes` | query | `boolean` | no |
| `includeDocuments` | query | `boolean` | no |
| `includeAttributes` | query | `boolean` | no |
