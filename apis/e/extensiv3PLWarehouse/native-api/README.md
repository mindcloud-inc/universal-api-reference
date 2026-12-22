# Extensiv 3PL Warehouse: Native API Reference

A consolidated summary of Extensiv 3PL Warehouse's API configuration and 47 documented operations, with links to official documentation.

- **Official docs:** https://developer.3plcentral.com/#34586810-c20c-410d-9295-9ae07aa10c54
- **OpenAPI specification:** https://developer.3plcentral.com/api/collections/8399762/SVn3tFsv?segregateAuth=true&versionTag=latest
- **API base URL:** `{connection}`

## Authentication

### REST API Token

Uses Extensiv REST API keys to request and refresh temporary bearer tokens through the documented token endpoint.

### Credentials

- **Client ID:** `clientId` · required
- **Client Secret:** `clientSecret` · required
- **User Login ID:** `userLoginId` · required · The Extensiv UserLogin ID supplied by the warehouse for API audit visibility.
- **Connection:** `connection` · required

Send these headers with each API request:

```http
Authorization: Bearer <custom.accessToken>
```

[Official authentication documentation](https://help.extensiv.com/rest-api/providing-rest-api-access)

## API conventions

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Accept` | `application/hal+json` |
| `Content-Type` | `application/json; charset=utf-8` |

Responses from this API use JSON.

## Pagination

Use `pgsiz` in the query string to set the page size (default 100; accepted range 1–1000). Use `pgnum` in the query string to choose the page; numbering starts at 1.

## Sorting

Set the sort field with `sort` in the query string. Only one sort field is accepted.

## Endpoints (47 documented)

| Operation | Method & path | Vendor docs |
| --- | --- | --- |
| [Activate Item](actions/activate-item.md) | `PUT /customers/{customer_id}/items/{item_id}/activator` | [docs](https://developer.3plcentral.com/#147cf0f8-52f8-4cc9-bd17-1f3038af55ce) |
| [Allocate Order](actions/allocate-order.md) | `PUT /orders/{order_id}/allocator` | [docs](https://developer.3plcentral.com/#351d84f9-b052-4ce1-bb8c-81b056718fb7) |
| [Cancel Order](actions/cancel-order.md) | `POST /orders/{order_id}/canceler` | [docs](https://developer.3plcentral.com/#c2536c33-2927-4b11-a5b0-cbb2945a3a34) |
| [Confirm Order](actions/confirm-order.md) | `POST /orders/{order_id}/confirmer` | [docs](https://developer.3plcentral.com/#a6faa97d-f151-4bf6-a971-1d557a6a7727) |
| [Confirm Orders](actions/confirm-orders.md) | `POST /orders/confirmer` | [docs](https://developer.3plcentral.com/#243451d3-2295-471c-b96d-35618c3c4f35) |
| [Confirm Receivers](actions/confirm-receivers.md) | `POST /inventory/receivers/confirmer` | [docs](https://developer.3plcentral.com/#880d3c1d-174c-452f-8b62-96c94b901859) |
| [Create Customer](actions/create-customer.md) | `POST /customers` | [docs](https://developer.3plcentral.com/#82ae6f4a-d994-41d4-92b5-1528505bc3ce) |
| [Create Item](actions/create-item.md) | `POST /customers/{customer_id}/items` | [docs](https://developer.3plcentral.com/#52eb274f-2841-4676-9234-145bf8791f9d) |
| [Create JTI Expected Receipt](actions/create-jti-expected-receipt.md) | `POST /inventory/receivers` | [docs](https://developer.3plcentral.com/#6b615f81-5197-4c21-be0a-ca63bc90e489) |
| [Create JTI Shipping Order](actions/create-jti-shipping-order.md) | `POST /orders` | [docs](https://developer.3plcentral.com/#d40d2679-5aa2-4080-8e85-78e3b38daedf) |
| [Create Order](actions/create-order.md) | `POST /orders` | [docs](https://developer.3plcentral.com/#d40d2679-5aa2-4080-8e85-78e3b38daedf) |
| [Create Purchase Order](actions/create-purchase-order.md) | `POST /inventory/pos` | [docs](https://developer.3plcentral.com/#d70157f6-f529-4630-bc42-bd5fa5e7604f) |
| [Create Receiver](actions/create-receiver.md) | `POST /inventory/receivers` | [docs](https://developer.3plcentral.com/#6b615f81-5197-4c21-be0a-ca63bc90e489) |
| [Deallocate Order](actions/deallocate-order.md) | `PUT /orders/{order_id}/deallocator` | [docs](https://developer.3plcentral.com/#0d12178e-36da-49ff-b0a1-97f7892e8b26) |
| [Get Access Token](actions/get-access-token.md) | `POST /AuthServer/api/Token` | [docs](https://help.extensiv.com/rest-api/providing-rest-api-access) |
| [Get Adjustment](actions/get-adjustment.md) | `GET /inventory/adjustments/{id}` | [docs](https://developer.3plcentral.com/#c398da1c-769e-41de-bb87-bce0ee2b0d1a) |
| [Get Customer](actions/get-customer.md) | `GET /customers/{customer_id}` | [docs](https://developer.3plcentral.com/#176ae241-2680-49d2-adb6-e62d16257e50) |
| [Get Item](actions/get-item.md) | `GET /customers/{customer_id}/items/{item_id}` | [docs](https://developer.3plcentral.com/#ce20abe5-3883-4de6-accd-9ea5c51baf0e) |
| [Get Order](actions/get-order.md) | `GET /orders/:order_id` | [docs](https://developer.3plcentral.com/#b630ace1-e5ac-4d87-89fd-7139537d4222) |
| [Get Order Fulfillment Inventory](actions/get-order-fulfillment-inventory.md) | `GET /orders/:order_id/fulfillinv` | [docs](https://developer.3plcentral.com/#01b3920e-ce49-4293-a941-4d31d1b3ec18) |
| [Get Order Packages](actions/get-order-packages.md) | `GET /orders/:order_id/packages` | [docs](https://developer.3plcentral.com/#f9f6a3e7-bd54-4e74-ad1e-ef5612e3aecc) |
| [Get Order Routing](actions/get-order-routing.md) | `GET /orders/:order_id/routing` | [docs](https://developer.3plcentral.com/#0e1f4912-0227-4c3b-b4f6-f26e128eab2a) |
| [Get Purchase Order](actions/get-purchase-order.md) | `GET /inventory/pos/:PO_id` | [docs](https://developer.3plcentral.com/#2ca928f1-22b1-4cb3-a49c-8139e3c645f1) |
| [Get Receiver](actions/get-receiver.md) | `GET /inventory/receivers/{receiver_id}` | [docs](https://developer.3plcentral.com/#8f070402-e181-4148-850c-f3e4e00eea37) |
| [Get User](actions/get-user.md) | `GET /uiproperties/users/:userId` | [docs](https://developer.3plcentral.com/#ce20abe5-3883-4de6-accd-9ea5c51baf0e) |
| [Import Items](actions/import-items.md) | `POST /customers/{customer_id}/itemimporter` | [docs](https://developer.3plcentral.com/#719cb0af-2862-470b-99ac-28176180a2e8) |
| [List Adjustments](actions/list-adjustments.md) | `GET /inventory/adjustments` | [docs](https://developer.3plcentral.com/#de6751d2-525e-4a26-86c7-737b6039765a) |
| [List Customer Retailers](actions/list-customer-retailers.md) | `GET /customers/{customer_id}/retailers` | [docs](https://developer.3plcentral.com/#b63a4a00-dff8-4f85-8374-754ad1e6a515) |
| [List Customers](actions/list-customers.md) | `GET /customers` | [docs](https://developer.3plcentral.com/#144b4e72-c081-4d61-8c8b-12dc7177d4b9) |
| [List Facilities](actions/list-facilities.md) | `GET /properties/facilities` | [docs](https://developer.3plcentral.com/#f89752ec-2582-4df4-a4a8-5382a685f3c7) |
| [List Inventory](actions/list-inventory.md) | `GET /inventory` | [docs](https://developer.3plcentral.com/#f00b82ce-9c3b-450b-b5f0-3f07eddde822) |
| [List Items](actions/list-items.md) | `GET /customers/:customer_id/items` | [docs](https://developer.3plcentral.com/#08fca3bb-ec7b-4cb9-8922-4a60f88fbebd) |
| [List Order Items](actions/list-order-items.md) | `GET /orders/:orderID/items` | [docs](https://developer.3plcentral.com/#34586810-c20c-410d-9295-9ae07aa10c54) |
| [List Orders](actions/list-orders.md) | `GET /orders` | [docs](https://developer.3plcentral.com/#34586810-c20c-410d-9295-9ae07aa10c54) |
| [List Purchase Orders](actions/list-purchase-orders.md) | `GET /inventory/pos` | [docs](https://developer.3plcentral.com/#26debcb8-ce01-4979-9ae8-842ab7e82c7f) |
| [List Receivers](actions/list-receivers.md) | `GET /inventory/receivers/:receiverID` | [docs](https://developer.3plcentral.com/#602fbc4b-4721-418d-8ee5-21166652d97a) |
| [List Returns](actions/list-returns.md) | `GET /inventory/receivers` | [docs](https://developer.3plcentral.com/#c1e83770-bc91-4a91-aaff-ebba1e27d136) |
| [List SKU Union Aliases](actions/list-sku-union-aliases.md) | `GET /customers/{customer_id}/skusunionaliases` | [docs](https://developer.3plcentral.com/#46ca3aae-459b-48a9-8d90-c0d4c106f0d1) |
| [List Stock Details](actions/list-stock-details.md) | `GET /inventory/stockdetails` | [docs](https://developer.3plcentral.com/#55d0d008-b3c4-4cbc-9f19-49c8f0978b10) |
| [List Stock Summaries](actions/list-stock-summaries.md) | `GET /inventory/stocksummaries` | [docs](https://developer.3plcentral.com/#dfcd2ea4-4ae4-452c-8aa4-198fed32d926) |
| [Update Item](actions/update-item.md) | `PUT /customers/{customer_id}/items/{item_id}` | [docs](https://developer.3plcentral.com/#a6b61ac6-a5d7-41f8-b795-d6022181f13a) |
| [Update Order Billing Details](actions/update-order-billing-details.md) | `PUT /orders/:order_id` | [docs](https://developer.3plcentral.com/#1690be7c-fddb-4859-9d97-70b6cabc7df9) |
| [Update Order Fulfillment Inventory](actions/update-order-fulfillment-inventory.md) | `PUT /orders/:order_id/fulfillinv` | [docs](https://developer.3plcentral.com/#bd20268f-6da7-4618-b5a6-a84a4d38b268) |
| [Update Order Packages](actions/update-order-packages.md) | `PUT /orders/:order_id/packages` | [docs](https://developer.3plcentral.com/#cec04b99-9e80-44e2-9715-42fc8019da00) |
| [Update Order Routing](actions/update-order-routing.md) | `PUT /orders/:order_id/routing` | [docs](https://developer.3plcentral.com/#2d829663-69bd-41dd-bddc-1a15930e0999) |
| [Update Purchase Order](actions/update-purchase-order.md) | `PUT /inventory/pos/{PO_id}` | [docs](https://developer.3plcentral.com/#184338c9-c315-4e7f-be47-16b5ff170264) |
| [Update Receiver](actions/update-receiver.md) | `PUT /inventory/receivers/{receiver_id}` | [docs](https://developer.3plcentral.com/#ec53ef22-dd93-4654-8933-a00b05cbfb50) |
