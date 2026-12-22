# <img src="https://images.mindcloud.co/apps/icons/205219029127785032_1775165810139.jpeg" alt="Zoho Billing logo" width="28" height="28"> Zoho Billing: Universal API

Manage subscriptions, customers, invoices, and billing catalogs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoBilling/latest
- **Category:** Commerce / Accounting
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/billing/
- **Vendor API docs:** https://www.zoho.com/billing/api/v1/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBilling/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Retrieve Customer](actions/retrieve-customer.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read |  |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create |  |
| [List Plans](actions/list-plans.md) | read |  |
| [Retrieve Plan](actions/retrieve-plan.md) | read |  |
| [Update Plan](actions/update-plan.md) | update |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [List Products](actions/list-products.md) | read |  |
| [Retrieve Product](actions/retrieve-product.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | update |  |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Reactivate Subscription](actions/reactivate-subscription.md) | update |  |
| [Retrieve Subscription](actions/retrieve-subscription.md) | read |  |
| [Update Subscription](actions/update-subscription.md) | update |  |

