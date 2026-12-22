# <img src="https://images.mindcloud.co/apps/icons/rye_1775744310148.png" alt="Rye logo" width="28" height="28"> Rye: Universal API

Access Rye's staging Universal Checkout REST API for billing, brands, checkout intents, products, payments, and shipments using a bearer-authenticated API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rye/latest
- **Category:** Commerce
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rye.com
- **Vendor API docs:** https://rye.com/docs/api-v2/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Lookup Product](actions/lookup-product.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rye/actions/lookup-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (18)

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Payment To Checkout Intent](actions/add-payment-to-checkout-intent.md) | update |  |
| [Confirm Checkout Intent](actions/confirm-checkout-intent.md) | update | Confirms a checkout intent in Rye. |
| [Create Checkout Intent](actions/create-checkout-intent.md) | create | Creates a checkout intent in Rye. |
| [Get Checkout Intent](actions/get-checkout-intent.md) | read | Retrieves a checkout intent from Rye. |
| [List Checkout Intents](actions/list-checkout-intents.md) | read | Retrieves checkout intents from Rye. |
| [Purchase Product](actions/purchase-product.md) | create | Creates a product purchase in Rye. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brand By Domain](actions/get-brand-by-domain.md) | read | Finds a brand in Rye by domain. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Top-Up Invoice](actions/create-top-up-invoice.md) | create | Creates an on-demand top-up invoice in Rye. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Info](actions/get-billing-info.md) | read | Retrieves billing info from Rye. |
| [Setup Drawdown Billing](actions/setup-drawdown-billing.md) | update | Updates drawdown billing settings in Rye. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves the drawdown balance from Rye. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Product](actions/lookup-product.md) | read | Finds a product in Rye by URL. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout Session](actions/create-checkout-session.md) | create | Creates a checkout session in Rye. |
| [Create Payment Gateway Session](actions/create-payment-gateway-session.md) | create | Creates a payment gateway session in Rye. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from Rye. |
| [List Checkout Intent Shipments](actions/list-checkout-intent-shipments.md) | read | Retrieves shipments for a checkout intent in Rye. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Rye. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves drawdown transactions from Rye. |

