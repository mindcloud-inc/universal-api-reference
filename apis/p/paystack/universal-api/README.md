# <img src="https://images.mindcloud.co/apps/icons/images_1773522889310.png" alt="Paystack logo" width="28" height="28"> Paystack: Universal API

Paystack: Accept payments, manage customers, subscriptions, products, payment pages, and payment requests

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paystack/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://paystack.com/
- **Vendor API docs:** https://paystack.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Transactions](actions/list-transactions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paystack/actions/list-transactions/run" \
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

### Bank

| Action | Operation | Description |
| --- | --- | --- |
| [List Banks](actions/list-banks.md) | read |  |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Fetch Customer](actions/fetch-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |
| [Whitelist/Blacklist Customer](actions/whitelist-blacklist-customer.md) | update |  |

### Payment Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create |  |
| [Fetch Page](actions/fetch-page.md) | read |  |
| [List Pages](actions/list-pages.md) | read |  |

### Payment Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Request](actions/create-payment-request.md) | create |  |
| [Fetch Payment Request](actions/fetch-payment-request.md) | read |  |
| [List Payment Requests](actions/list-payment-requests.md) | read |  |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Plan](actions/create-plan.md) | create |  |
| [Fetch Plan](actions/fetch-plan.md) | read |  |
| [List Plans](actions/list-plans.md) | read |  |
| [Update Plan](actions/update-plan.md) | update |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Fetch Product](actions/fetch-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [Fetch Subscription](actions/fetch-subscription.md) | read |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Transaction](actions/fetch-transaction.md) | read |  |
| [Initialize Transaction](actions/initialize-transaction.md) | create |  |
| [List Transactions](actions/list-transactions.md) | read |  |
| [Verify Transaction](actions/verify-transaction.md) | read |  |

### Transaction Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Transactions](actions/export-transactions.md) | read |  |

### Transaction Totals Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Totals](actions/get-transaction-totals.md) | read |  |

