# Shopify: Native API Reference

A consolidated summary of Shopify's API configuration and 27 documented operations, with links to official documentation.

- **Official docs:** https://shopify.dev/docs/api
- **REST base URL:** `https://{storeName}.myshopify.com/admin/api/`
- **GraphQL base URL:** `https://{storeName}.myshopify.com/admin/api/`

## Authentication

### API Key

### Credentials

- **API Key:** `apiKey` · required
- **Store Name:** `storeName` · required · Enter your store's myshopify.com subdomain only. For example, enter example-store for example-store.myshopify.com; omit https:// and .myshopify.com.

Send these headers with each API request:

```http
Authorization: Bearer <apiKey>
```

[Official authentication documentation](https://shopify.dev/docs/apps/build/authentication-authorization/legacy/admin-custom-apps)

### OAuth 2.0

### Credentials

- **Store Name:** `storeName` · required
- **Client ID:** `clientID` · required
- **Client Secret:** `clientSecret` · required

Register an OAuth application with the provider to obtain client credentials and configure its redirect URI.

1. Send the user to https://{{credentials.storeName}}.myshopify.com/admin/oauth/authorize to approve access.
2. Exchange the returned authorization code with a POST request to https://{{credentials.storeName}}.myshopify.com/admin/oauth/access_token.
3. Send the resulting access token as `Authorization: Bearer <accessToken>` on API requests.

Requested scopes: `read_customers,write_customers,write_draft_orders,read_draft_orders,write_inventory,read_inventory,read_orders,write_orders,read_product_feeds,write_product_feeds,read_product_listings,write_product_listings,read_products,write_products,customer_read_companies,customer_write_companies,customer_write_customers,customer_read_customers,customer_read_orders,customer_write_orders,read_all_orders,read_returns`.

The flow supports refresh tokens. Refresh expired access tokens with a POST request to https://{{credentials.storeName}}.myshopify.com/admin/oauth/access_token.

[Official authentication documentation](https://shopify.dev/docs/api/usage/authentication)

## API conventions

### REST

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

Responses from this API use JSON.

### GraphQL

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

## Pagination

- **REST:** Use `limit` in the request body to set the page size (default 20; accepted range 1–250). Use `cursor` in the request body as the pagination cursor.
- **GraphQL:** Use `limit` in the request parameters to set the page size (default 50; accepted range 1–250). Use `cursor` in the request parameters as the pagination cursor.

## Sorting

- **GraphQL:** Send sorting in the request body. Only one sort field is accepted.

## Retry behavior

- **REST:** Multiply the delay by 2 after each failed attempt.

## Endpoints (27 documented)

| Operation | API | Method & path | Vendor docs |
| --- | --- | --- | --- |
| [Activate Inventory Item](actions/activate-inventory-item.md) | GraphQL | `POST /:apiVersion/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/mutations/inventoryActivate) |
| [Add Tags to Order](actions/add-tags-to-order.md) | REST | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/mutations/tagsAdd) |
| [Assign Customer to Company](actions/assign-customer-to-company.md) | GraphQL | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/2026-07/mutations/companyAssignCustomerAsContact) |
| [Create Company](actions/create-company.md) | GraphQL | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/2026-07/mutations/companyCreate) |
| [Create Company Contact](actions/create-company-contact.md) | GraphQL | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/2026-07/mutations/companyContactCreate) |
| [Create or Update Product](actions/create-or-update-product.md) | GraphQL | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/2026-07/mutations/productSet) |
| [Create Order Fulfillment](actions/create-order-fulfillment-graph-ql.md) | REST | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/mutations/fulfillmentCreate) |
| [Create Webhook Subscription (HTTP)](actions/create-webhook-subscription-http.md) | REST | `POST 2024-10/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/mutations/webhookSubscriptionCreate) |
| [Get Inventory Bulk Export Status](actions/get-inventory-bulk-export-status.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/usage/bulk-operations/queries) |
| [List Order Payment Transactions](actions/get-order-transactions-graph-ql.md) | REST | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/order) |
| [Get Product Variant by SKU](actions/get-product-variant-by-sku.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/productVariants) |
| [GraphQL - Get Records (Paginated)](actions/graphql-get-records-paginated.md) | GraphQL | `POST :version/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest) |
| [GraphQL - Get Records (Unwrapped Edges)](actions/graphql-get-records-unwrapped-edges.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest) |
| [List All Orders](actions/list-all-orders-graphql.md) | REST | `POST 2025-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/orders) |
| [List Companies](actions/list-companies-graphql.md) | GraphQL | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/2026-07/queries/companies) |
| [List Customers](actions/list-customers-graphql.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/customers) |
| [List Deleted Product Events](actions/list-deleted-product-events.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/unstable/queries/events) |
| [List Locations](actions/list-locations.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/locations) |
| [List Orders](actions/list-orders.md) | REST | `POST 2025-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/orders) |
| [List Price Lists](actions/list-price-lists.md) | GraphQL | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/2026-07/queries/priceLists) |
| [List Product Variants](actions/list-product-variants.md) | GraphQL | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/productVariants) |
| [List Products](actions/list-products.md) | GraphQL | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/products) |
| [List Publication Channels](actions/list-publication-channels.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/publications) |
| [List Selling Plan Groups](actions/list-selling-plan-groups.md) | REST | `POST 2024-10/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/queries/sellingPlanGroups) |
| [Set Fixed Price on Price List](actions/set-fixed-price-on-price-list.md) | GraphQL | `POST 2026-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/mutations/pricelistfixedpricesadd) |
| [Start Inventory Bulk Export](actions/start-inventory-bulk-export.md) | REST | `POST 2026-01/graphql.json` | [docs](https://shopify.dev/docs/api/usage/bulk-operations/queries) |
| [Update Product (GraphQL)](actions/update-product-graphql.md) | REST | `POST 2024-07/graphql.json` | [docs](https://shopify.dev/docs/api/admin-graphql/latest/mutations/productSet) |
