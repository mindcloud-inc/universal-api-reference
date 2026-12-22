# <img src="https://images.mindcloud.co/apps/icons/copperx-icon_1775658056761.png" alt="Copperx logo" width="28" height="28"> Copperx: Universal API

Copperx API for managing organizations, payment settings, customers, invoices, payment links, checkout sessions, products, prices, tax rates, subscriptions, webhooks, and related payment operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/copperx/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.copperx.io
- **Vendor API docs:** https://copperx.readme.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/copperx/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Assets](actions/list-assets.md) | read | Retrieves all asset records from Copperx. |

### Chain

| Action | Operation | Description |
| --- | --- | --- |
| [List Chains](actions/list-chains.md) | read | Retrieves all chain records from Copperx. |

### Checkout Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Checkout Session](actions/get-checkout-session.md) | read | Retrieves a checkout session from Copperx. |
| [List Checkout Sessions](actions/list-checkout-sessions.md) | read | Retrieves all checkout sessions from Copperx. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves customer record details from Copperx. |
| [List Customers](actions/list-customers.md) | read | Retrieves all customer records from Copperx. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate Invoice](actions/duplicate-invoice.md) | update | Duplicates an existing invoice in Copperx. |
| [Finalize Invoice](actions/finalize-invoice.md) | update | Finalizes an existing invoice in Copperx. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves invoice record details from Copperx. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves all invoice records from Copperx. |
| [Send Invoice](actions/send-invoice.md) | update | Sends an invoice and finalizes it if needed in Copperx. |
| [Void Invoice](actions/void-invoice.md) | update | Voids an existing invoice in Copperx. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Info](actions/get-organization-info.md) | read | Retrieves organization record details from Copperx. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Payment Link](actions/activate-payment-link.md) | update | Activates a payment link in Copperx. |
| [Deactivate Payment Link](actions/deactivate-payment-link.md) | update | Deactivates a payment link in Copperx. |
| [Get Payment Link](actions/get-payment-link.md) | read | Retrieves a payment link from Copperx. |
| [Get Payment Setting](actions/get-payment-setting.md) | read | Retrieves organization payment settings from Copperx. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves all payment links from Copperx. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Price](actions/get-price.md) | read | Retrieves price record details from Copperx. |
| [Get Price Constants](actions/get-price-constants.md) | read | Retrieves pricing constant values from Copperx. |
| [List Prices](actions/list-prices.md) | read | Retrieves all price records from Copperx. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Product](actions/activate-product.md) | update | Activates an existing product in Copperx. |
| [Deactivate Product](actions/deactivate-product.md) | update | Deactivates an existing product in Copperx. |
| [Get Product](actions/get-product.md) | read | Retrieves product record details from Copperx. |
| [List Products](actions/list-products.md) | read | Retrieves all product records from Copperx. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves subscription record details from Copperx. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves all subscription records from Copperx. |

### Tax Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tax Rate](actions/get-tax-rate.md) | read | Retrieves a tax rate from Copperx. |
| [List Tax Rates](actions/list-tax-rates.md) | read | Retrieves all tax rates from Copperx. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves all transaction records from Copperx. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Copperx. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Endpoint](actions/get-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Copperx. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves all webhook endpoints from Copperx. |

### Withdrawal Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Withdrawal Address](actions/get-withdrawal-address.md) | read | Retrieves a withdrawal address from Copperx. |
| [List Withdrawal Addresses](actions/list-withdrawal-addresses.md) | read | Retrieves all withdrawal addresses from Copperx. |

