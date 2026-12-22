# <img src="https://images.mindcloud.co/apps/icons/shopify_1776706561167.png" alt="Shopify logo" width="28" height="28"> Shopify: Universal API

Manage products, orders, customers, and inventory levels

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shopify/latest
- **Category:** Commerce
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** shopify.com
- **Vendor API docs:** https://shopify.dev/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopify/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Admin Graphql Api

| Action | Operation | Description |
| --- | --- | --- |
| [GraphQL - Get Records (Paginated)](actions/graphql-get-records-paginated.md) | read | Retrieves records from Shopify with paginated GraphQL queries. |
| [GraphQL - Get Records (Unwrapped Edges)](actions/graphql-get-records-unwrapped-edges.md) | read | Retrieves records from Shopify from nested GraphQL edges. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [List Publication Channels](actions/list-publication-channels.md) | read | Retrieves publication channels from Shopify. |
| [List Selling Plan Groups](actions/list-selling-plan-groups.md) | read | Retrieves selling plan groups from Shopify. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create |  |
| [List Companies](actions/list-companies-graphql.md) | read | Retrieves companies from Shopify with GraphQL. |

### Company Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Customer to Company](actions/assign-customer-to-company.md) | update |  |
| [Create Company Contact](actions/create-company-contact.md) | create |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Deleted Product Events](actions/list-deleted-product-events.md) | read | Retrieves deleted product events from Shopify. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Start Inventory Bulk Export](actions/start-inventory-bulk-export.md) | read |  |

### Inventory Export

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Bulk Export Status](actions/get-inventory-bulk-export-status.md) | read |  |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Inventory Item](actions/activate-inventory-item.md) | create | Activates an inventory item in Shopify. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from Shopify. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags to Order](actions/add-tags-to-order.md) | update |  |

### Order Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Fulfillment](actions/create-order-fulfillment-graph-ql.md) | create |  |

### Order Payment Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Payment Transactions](actions/get-order-transactions-graph-ql.md) | read |  |

### Price List

| Action | Operation | Description |
| --- | --- | --- |
| [List Price Lists](actions/list-price-lists.md) | read |  |
| [Set Fixed Price on Price List](actions/set-fixed-price-on-price-list.md) | update |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Product](actions/create-or-update-product.md) | update |  |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Variant by SKU](actions/get-product-variant-by-sku.md) | read | Finds product variants in Shopify by SKU. |
| [List Product Variants](actions/list-product-variants.md) | read | Retrieves product variants from Shopify. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from Shopify with GraphQL. |
| [Update Product (GraphQL)](actions/update-product-graphql.md) | update | Updates an existing product in Shopify. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers-graphql.md) | read | Retrieves customers from Shopify with GraphQL. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List All Orders](actions/list-all-orders-graphql.md) | read | Retrieves orders from Shopify with GraphQL. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Shopify with GraphQL. |

### Webhooks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription (HTTP)](actions/create-webhook-subscription-http.md) | create | Creates an HTTP webhook subscription in Shopify. |

