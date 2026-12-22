# <img src="https://images.mindcloud.co/apps/icons/5e2ec9c05b8bed8f33bd4eb4-favicon_1777490028969.jpeg" alt="B2B Wave logo" width="28" height="28"> B2B Wave: Universal API

Manage wholesale products, customers, pricing, and orders.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/b2BWave/latest
- **Category:** Commerce
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.b2bwave.com/
- **Vendor API docs:** https://docs.b2bwave.com/category/97-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Categories](actions/list-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [List Addresses](actions/list-addresses.md) | read | Retrieves customer addresses from B2B Wave. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from B2B Wave. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Options](actions/list-options.md) | read | Retrieves product options and values from B2B Wave. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from B2B Wave. |

### Discounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Discounts](actions/list-product-discounts.md) | read | Retrieves product discounts from B2B Wave. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from B2B Wave. |

### Price Books

| Action | Operation | Description |
| --- | --- | --- |
| [List Price Lists](actions/list-price-lists.md) | read | Retrieves price lists from B2B Wave. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Customer Prices](actions/list-product-customer-prices.md) | read | Retrieves customer-specific product prices from B2B Wave. |
| [List Product Prices](actions/list-product-prices.md) | read | Retrieves product prices from B2B Wave. |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Variants](actions/list-product-variants.md) | read | Retrieves product variants from B2B Wave. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from B2B Wave. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Options](actions/list-shipping-options.md) | read | Retrieves shipping options from B2B Wave. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Statuses](actions/list-order-statuses.md) | read | Retrieves order statuses from B2B Wave. |
| [List Product Statuses](actions/list-product-statuses.md) | read | Retrieves product statuses from B2B Wave. |

### Tax Codes

| Action | Operation | Description |
| --- | --- | --- |
| [List VAT Classes](actions/list-vat-classes.md) | read | Retrieves VAT classes from B2B Wave. |
| [List VAT Groups](actions/list-vat-groups.md) | read | Retrieves VAT groups from B2B Wave. |
| [List VAT Rules](actions/list-vat-rules.md) | read | Retrieves VAT rules from B2B Wave. |

### Tax Rates

| Action | Operation | Description |
| --- | --- | --- |
| [List VAT Rates](actions/list-vat-rates.md) | read | Retrieves VAT rates from B2B Wave. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Reps](actions/list-sales-reps.md) | read | Retrieves sales reps from B2B Wave. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from B2B Wave. |

