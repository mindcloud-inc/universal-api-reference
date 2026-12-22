# <img src="https://images.mindcloud.co/apps/icons/swell_1775845634752.png" alt="Swell logo" width="28" height="28"> Swell: Universal API

Manage products, orders, customers, subscriptions, and promotions in Swell

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/swell/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.swell.is
- **Vendor API docs:** https://developers.swell.is/backend-api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swell/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [Delete Account](actions/delete-account.md) | delete |  |
| [Get Account](actions/get-account.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Cart

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cart](actions/create-cart.md) | create |  |
| [Delete Cart](actions/delete-cart.md) | delete |  |
| [Get Cart](actions/get-cart.md) | read |  |
| [List Carts](actions/list-carts.md) | read |  |
| [Update Cart](actions/update-cart.md) | update |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create |  |
| [Delete Category](actions/delete-category.md) | delete |  |
| [Get Category](actions/get-category.md) | read |  |
| [List Categories](actions/list-categories.md) | read |  |
| [Update Category](actions/update-category.md) | update |  |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create |  |
| [Delete Coupon](actions/delete-coupon.md) | delete |  |
| [Get Coupon](actions/get-coupon.md) | read |  |
| [List Coupons](actions/list-coupons.md) | read |  |
| [Update Coupon](actions/update-coupon.md) | update |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Delete Order](actions/delete-order.md) | delete |  |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [Update Order](actions/update-order.md) | update |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Product](actions/delete-product.md) | delete |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Promotion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Promotion](actions/create-promotion.md) | create |  |
| [Delete Promotion](actions/delete-promotion.md) | delete |  |
| [Get Promotion](actions/get-promotion.md) | read |  |
| [List Promotions](actions/list-promotions.md) | read |  |
| [Update Promotion](actions/update-promotion.md) | update |  |

### Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Variant](actions/create-variant.md) | create |  |
| [Delete Variant](actions/delete-variant.md) | delete |  |
| [Get Variant](actions/get-variant.md) | read |  |
| [List Variants](actions/list-variants.md) | read |  |
| [Update Variant](actions/update-variant.md) | update |  |

