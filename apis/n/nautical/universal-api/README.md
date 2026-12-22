# <img src="https://images.mindcloud.co/apps/icons/nautical_1775498488654.png" alt="Nautical logo" width="28" height="28"> Nautical: Universal API

Access Nautical marketplace data through the authenticated Traide GraphQL API using a tenant-specific bearer token and tenant header.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nautical/latest
- **Category:** Commerce
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.thetraide.com/headless
- **Vendor API docs:** https://guide.thetraide.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [List Apps](actions/list-apps.md) | read | Retrieves a list of apps from Nautical. |

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Attributes](actions/list-attributes.md) | read | Retrieves a list of attributes from Nautical. |

### Attribute Value

| Action | Operation | Description |
| --- | --- | --- |
| [List Attribute Values](actions/list-attribute-values.md) | read | Retrieves a list of attribute values from Nautical. |

### Avalara Request Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Avalara Request Logs](actions/list-avalara-request-logs.md) | read | Retrieves a list of Avalara request logs from Nautical. |

### Checkout Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkout Events](actions/list-checkout-events.md) | read | Retrieves a list of checkout events from Nautical. |

### Checkout Line

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkout Lines](actions/list-checkout-lines.md) | read | Retrieves a list of checkout lines from Nautical. |

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkouts](actions/list-checkouts.md) | read | Retrieves a list of checkouts from Nautical. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List Collections](actions/list-collections.md) | read | Retrieves a list of collections from Nautical. |

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [List Content](actions/list-content.md) | read | Retrieves a list of content from Nautical. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves a list of countries from Nautical. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves a list of currencies from Nautical. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Nautical. |

### Digital Content

| Action | Operation | Description |
| --- | --- | --- |
| [List Digital Contents](actions/list-digital-contents.md) | read | Retrieves a list of digital contents from Nautical. |

### Draft Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Draft Orders](actions/list-draft-orders.md) | read | Retrieves a list of draft orders from Nautical. |

### Email Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Logs](actions/list-email-logs.md) | read | Retrieves a list of email logs from Nautical. |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves a list of email templates from Nautical. |

### Export File

| Action | Operation | Description |
| --- | --- | --- |
| [List Export Files](actions/list-export-files.md) | read | Retrieves a list of export files from Nautical. |

### Import File

| Action | Operation | Description |
| --- | --- | --- |
| [List Import Files](actions/list-import-files.md) | read | Retrieves a list of import files from Nautical. |

### Marketplace Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Marketplace Subscriptions](actions/list-marketplace-subscriptions.md) | read | Retrieves a list of marketplace subscriptions from Nautical. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [List Media](actions/list-media.md) | read | Retrieves a list of media from Nautical. |

### Menu

| Action | Operation | Description |
| --- | --- | --- |
| [List Menus](actions/list-menus.md) | read | Retrieves a list of menus from Nautical. |

### Menu Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Menu Items](actions/list-menu-items.md) | read | Retrieves a list of menu items from Nautical. |

### Nautical Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Nautical Orders](actions/list-nautical-orders.md) | read | Retrieves a list of Nautical orders. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from Nautical. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves a list of payments from Nautical. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [List Payouts](actions/list-payouts.md) | read | Retrieves a list of payouts from Nautical. |

### Permission Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Permission Groups](actions/list-permission-groups.md) | read | Retrieves a list of permission groups from Nautical. |

### Plugin

| Action | Operation | Description |
| --- | --- | --- |
| [List Plugins](actions/list-plugins.md) | read | Retrieves a list of plugins from Nautical. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Nautical. |

### Product Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Types](actions/list-product-types.md) | read | Retrieves a list of product types from Nautical. |

### Product Variant

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Variants](actions/list-product-variants.md) | read | Retrieves a list of product variants from Nautical. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [List Refunds](actions/list-refunds.md) | read | Retrieves a list of refunds from Nautical. |

### Return

| Action | Operation | Description |
| --- | --- | --- |
| [List Returns](actions/list-returns.md) | read | Retrieves a list of returns from Nautical. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales](actions/list-sales.md) | read | Retrieves a list of sales from Nautical. |

