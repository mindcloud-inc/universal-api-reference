# <img src="https://images.mindcloud.co/apps/icons/you-can_1776695993560.png" alt="YouCan logo" width="28" height="28"> YouCan: Universal API

YouCan store admin integration for products, orders, customers, coupons, and pages.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/youCan/latest
- **Category:** Commerce
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://youcan.shop
- **Vendor API docs:** https://developer.youcan.shop/store-admin/introduction/oauth

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youCan/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a new coupon in YouCan. |
| [Delete Coupon](actions/delete-coupon.md) | delete | Deletes an existing coupon from YouCan. |
| [Get Coupon](actions/get-coupon.md) | read | Retrieves details for a coupon from YouCan. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves a list of coupons from YouCan. |
| [Update Coupon](actions/update-coupon.md) | update | Updates an existing coupon in YouCan. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in YouCan. |
| [Create Customer Address](actions/create-customer-address.md) | create | Creates a customer address in YouCan. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from YouCan. |
| [Get Customer](actions/get-customer.md) | read | Retrieves details for a customer from YouCan. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from YouCan. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in YouCan. |
| [Update Customer Address](actions/update-customer-address.md) | update | Updates an existing customer address in YouCan. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Close Order](actions/close-order.md) | update | Updates an order in YouCan by closing it. |
| [Create Order](actions/create-order.md) | create | Creates a new order in YouCan. |
| [Fulfill Order](actions/fulfill-order.md) | update | Updates an order in YouCan by fulfilling it. |
| [Get Order](actions/get-order.md) | read | Retrieves details for an order from YouCan. |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from YouCan. |
| [Mark Order As Paid](actions/mark-order-as-paid.md) | update | Updates an order in YouCan by marking it paid. |
| [Order Statuses](actions/order-statuses.md) | read | Retrieves custom order statuses from YouCan. |
| [Update Order Status](actions/update-order-status.md) | update | Updates an order status in YouCan. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in YouCan. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from YouCan. |
| [Get Page](actions/get-page.md) | read | Retrieves details for a page from YouCan. |
| [List Pages](actions/list-pages.md) | read | Retrieves a list of pages from YouCan. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in YouCan. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in YouCan. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from YouCan. |
| [Get Product](actions/get-product.md) | read | Retrieves details for a product from YouCan. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from YouCan. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in YouCan. |

