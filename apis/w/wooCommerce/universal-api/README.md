# <img src="https://images.mindcloud.co/apps/icons/woo-commerce_1773670558737.png" alt="WooCommerce logo" width="28" height="28"> WooCommerce: Universal API

Manage WooCommerce products, orders, customers, and store settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wooCommerce/latest
- **Category:** Commerce
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://woocommerce.com
- **Vendor API docs:** https://woocommerce.github.io/woocommerce-rest-api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wooCommerce/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (26)

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a new coupon in WooCommerce. |
| [Delete Coupon](actions/delete-coupon.md) | delete | Deletes an existing coupon from WooCommerce. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves coupons from WooCommerce. |
| [Retrieve Coupon](actions/retrieve-coupon.md) | read | Retrieves a coupon from WooCommerce. |
| [Update Coupon](actions/update-coupon.md) | update | Updates an existing coupon in WooCommerce. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in WooCommerce. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from WooCommerce. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from WooCommerce. |
| [Retrieve Customer](actions/retrieve-customer.md) | read | Retrieves a customer from WooCommerce. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in WooCommerce. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in WooCommerce. |
| [Create Order Note](actions/create-order-note.md) | update | Creates an order note in WooCommerce. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from WooCommerce. |
| [Get Order Note](actions/get-order-note.md) | read |  |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from WooCommerce. |
| [Retrieve Order](actions/retrieve-order.md) | read | Retrieves an order from WooCommerce. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in WooCommerce. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in WooCommerce. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from WooCommerce. |
| [Duplicate Product](actions/duplicate-product.md) | create | Creates a duplicate product in WooCommerce. |
| [List Products](actions/list-products.md) | read | Retrieves products from WooCommerce. |
| [Retrieve Product](actions/retrieve-product.md) | read | Retrieves a product from WooCommerce. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in WooCommerce. |

### Product Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Category](actions/create-product-category.md) | create | Creates a new product category in WooCommerce. |
| [List Product Categories](actions/list-product-categories.md) | read | Retrieves product categories from WooCommerce. |
| [Retrieve Product Category](actions/retrieve-product-category.md) | read | Retrieves a product category from WooCommerce. |

