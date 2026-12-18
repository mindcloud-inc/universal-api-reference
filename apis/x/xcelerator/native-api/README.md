# Xcelerator: Native API Reference

A consolidated summary of Xcelerator's API configuration and 11 documented operations, with links to official documentation.

- **Official docs:** https://linear.app/mindcloud/document/project-details-96ddeacd4215
- **API base URL:** `{baseURL}/Axis/`

## Authentication

### Custom

### Credentials

- **Base URL:** `baseURL` · required
- **User:** `user` · required
- **Password:** `password` · required

Send these headers with each API request:

```http
Authorization: Bearer <custom.accessToken>
```

[Official authentication documentation](https://keysoftwaresystems.atlassian.net/wiki/spaces/XKB/pages/595689546/AXIS%2B-%2BConnecting%2Bwith%2Byour%2BPartner)

## API conventions

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

## Pagination

Use `recordsPerPage` in the query string to set the page size (default 25; accepted range 1–250). Use `pageNumber` in the query string to choose the page; numbering starts at 1.

## Endpoints (11 documented)

| Operation | Method & path | Vendor docs |
| --- | --- | --- |
| [Create Orders](actions/create-orders.md) | `POST v4/Order/SubmitOrders` | [docs](https://xcel.taracan.com/Axis/swagger/ui/index#!/OrderV4/OrderV4_SubmitOrders) |
| [Get All Orders](actions/get-all-orders.md) | `GET v4/Order/GetAllOrders` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetAllOrders) |
| [Get Completed Orders](actions/get-completed-orders.md) | `GET v4/Order/GetCompletedOrders` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetCompletedOrders) |
| [Get Invoice](actions/get-invoice.md) | `GET v1/Invoice/GetInvoice` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/Invoice/Invoice_GetInvoice) |
| [Get Invoices](actions/get-invoices.md) | `GET v1/Invoice/GetInvoices` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/Invoice/Invoice_GetInvoices) |
| [Get Label](actions/get-label.md) | `GET v1/Label/GetLabel` |  |
| [Get Order](actions/get-order.md) | `GET v4/Order/GetOrders` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetOrders) |
| [Get Order Image](actions/get-order-image.md) | `GET v4/Order/GetOrderImage` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetOrderImage) |
| [Get Package Types](actions/get-package-types.md) | `GET v4/PackageType/GetPackageTypes` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/PackageTypeV4/PackageTypeV4_GetPackageTypes) |
| [Get Service Types](actions/get-service-types.md) | `GET v2/ServiceType/GetServiceTypes` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/ServiceTypeV2/ServiceTypeV2_GetServiceTypes) |
| [Get Vehicle Types](actions/get-vehicle-types.md) | `GET v3/VehicleType/GetVehicleTypes` | [docs](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/VehicleTypeV3/VehicleTypeV3_GetVehicleTypes) |
