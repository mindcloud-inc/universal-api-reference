# <img src="https://images.mindcloud.co/apps/icons/ecwid_1773256323165.png" alt="Ecwid logo" width="28" height="28"> Ecwid: Universal API

Manage Ecwid products, orders, customers, and store data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ecwid/latest
- **Category:** Commerce
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ecwid.com/
- **Vendor API docs:** https://docs.ecwid.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Store Profile](actions/get-store-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ecwid/actions/get-store-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Search Product Brands](actions/search-product-brands.md) | read | Finds product brands in Ecwid. |

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Abandoned Cart](actions/get-abandoned-cart.md) | read | Retrieves an abandoned cart from Ecwid. |
| [Search Abandoned Carts](actions/search-abandoned-carts.md) | read | Finds abandoned carts in Ecwid. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Ecwid. |
| [Search Categories](actions/search-categories.md) | read | Finds categories in Ecwid. |
| [Search Categories by Path](actions/search-categories-by-path.md) | read | Finds categories in Ecwid by path. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Search Discount Coupons](actions/search-discount-coupons.md) | read | Finds discount coupons in Ecwid. |

### Customergroup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Group](actions/get-customer-group.md) | read | Retrieves a customer group from Ecwid. |
| [Search Customer Groups](actions/search-customer-groups.md) | read | Finds customer groups in Ecwid. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Ecwid. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in Ecwid. |

### Inventorylevel

| Action | Operation | Description |
| --- | --- | --- |
| [Adjust Product Stock](actions/adjust-product-stock.md) | update | Updates product stock in Ecwid. |

### Orderextrafield

| Action | Operation | Description |
| --- | --- | --- |
| [Search Order Extra Fields](actions/search-order-extra-fields.md) | read | Finds order extra fields in Ecwid. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Last Order](actions/get-last-order.md) | read | Retrieves the last order from Ecwid. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Ecwid. |
| [Search Orders](actions/search-orders.md) | read | Finds orders in Ecwid. |

### Orderstatus

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Status](actions/get-order-status.md) | read | Retrieves an order status from Ecwid. |
| [Search Order Statuses](actions/search-order-statuses.md) | read | Finds order statuses in Ecwid. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Search Products](actions/search-products.md) | read | Finds products in Ecwid. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Ecwid. |

### Productswatch

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recently Used Product Swatches](actions/get-recently-used-product-swatches.md) | read | Retrieves recently used product swatches from Ecwid. |

### Repeatorderurl

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repeat Order URL](actions/get-repeat-order-url.md) | read | Retrieves a repeat order URL from Ecwid. |

### Shippingoption

| Action | Operation | Description |
| --- | --- | --- |
| [Search Shipping Options](actions/search-shipping-options.md) | read | Finds shipping options in Ecwid. |

### Storeprofile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store Profile](actions/get-store-profile.md) | read | Retrieves a store profile from Ecwid. |

