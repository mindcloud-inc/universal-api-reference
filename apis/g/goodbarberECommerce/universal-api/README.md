# <img src="https://images.mindcloud.co/apps/icons/goodbarber-ecommerce_1773936348092.png" alt="Goodbarber eCommerce logo" width="28" height="28"> Goodbarber eCommerce: Universal API

Manage catalog, customers, orders, promotions, loyalty, push, and analytics for a GoodBarber Shopping app through the GoodBarber Commerce Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goodbarberECommerce/latest
- **Category:** Commerce
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.goodbarber.com/ecommerce/
- **Vendor API docs:** https://commerce.goodbarber.dev/publicapi/v2/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodbarberECommerce/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (31)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Front JWT](actions/validate-front-jwt.md) | read |  |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read |  |
| [List Collections](actions/list-collections.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Invoice](actions/get-order-invoice.md) | read |  |

### Loyalty Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Loyalty Points](actions/get-user-loyalty-points.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Product](actions/delete-product.md) | delete |  |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Product Paragraph

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Paragraphs](actions/list-product-paragraphs.md) | read |  |

### Product Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Variant](actions/get-product-variant.md) | read |  |

### Prospect

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prospect](actions/get-prospect.md) | read |  |
| [List Prospects](actions/list-prospects.md) | read |  |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Shipping](actions/get-order-shipping.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### Traffic Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Views Per Week Day](actions/get-page-views-per-week-day.md) | read |  |
| [List App Downloads](actions/list-app-downloads.md) | read |  |
| [List App Global Downloads](actions/list-app-global-downloads.md) | read |  |
| [List App Launches](actions/list-app-launches.md) | read |  |
| [List Page Views](actions/list-page-views.md) | read |  |
| [List Session Times](actions/list-session-times.md) | read |  |
| [List Unique App Launches](actions/list-unique-app-launches.md) | read |  |

### Variant Option

| Action | Operation | Description |
| --- | --- | --- |
| [Create Variant Option](actions/create-variant-option.md) | create |  |
| [Delete Variant Option](actions/delete-variant-option.md) | delete |  |
| [List Variant Options](actions/list-variant-options.md) | read |  |
| [Update Variant Option](actions/update-variant-option.md) | update |  |

