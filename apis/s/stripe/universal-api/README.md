# <img src="https://images.mindcloud.co/apps/icons/stripe-1776710109471_1777995197269.png" alt="Stripe logo" width="28" height="28"> Stripe: Universal API

Accept payments, manage subscriptions, invoice customers, and reconcile revenue.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stripe/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 56
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stripe.com
- **Vendor API docs:** https://docs.stripe.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (56)

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Balance](actions/retrieve-balance.md) | read |  |

### Billing Portal Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billing Portal Session](actions/create-billing-portal-session.md) | create |  |

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [List Charges](actions/list-charges.md) | read |  |
| [Retrieve Charge](actions/retrieve-charge.md) | read |  |

### Checkout Session

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkout Sessions](actions/list-checkout-sessions.md) | read |  |

### Checkout Session Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkout Session Line Items](actions/list-checkout-session-line-items.md) | read | Retrieves line items for a Stripe checkout session. |

### Checkout.session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout Session](actions/create-checkout-session.md) | create | Creates a new checkout session in Stripe. |
| [Create Variable-Amount Checkout Session](actions/create-checkout-session-copy.md) | create | Creates a new checkout session in Stripe. |
| [Create Setup Checkout Session – Stripe to Aspire Sync](actions/create-setup-checkout-session-stripe-to-aspire-sync.md) | create |  |
| [Expire Checkout Session](actions/expire-checkout-session.md) | update | Expires an existing checkout session in Stripe. |
| [Retrieve Checkout Session](actions/retrieve-checkout-session.md) | read | Retrieves a checkout session from Stripe. |

### Credit Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Credit Notes](actions/list-credit-notes.md) | read |  |
| [Retrieve Credit Note](actions/retrieve-credit-note.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Stripe. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from your Stripe account. |
| [Retrieve Customer](actions/retrieve-customer.md) | read | Retrieves a customer from your Stripe account. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in Stripe by search query. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Stripe. |

### Dispute

| Action | Operation | Description |
| --- | --- | --- |
| [List Disputes](actions/list-disputes.md) | read |  |
| [Retrieve Dispute](actions/retrieve-dispute.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read |  |
| [Retrieve Event](actions/retrieve-event.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Preview Invoice](actions/create-preview-invoice.md) | create |  |
| [Retrieve Invoice](actions/retrieve-invoice.md) | read |  |
| [Search Invoices](actions/search-invoices.md) | read |  |

### Invoice Line Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Line Items](actions/list-invoice-line-items.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from your Stripe account. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance Transactions](actions/get-balance-transactions.md) | read |  |
| [List Payouts](actions/list-payouts.md) | read |  |
| [Retrieve SetupIntent](actions/retrieve-setup-intent.md) | read |  |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Payment Methods](actions/list-customer-payment-methods.md) | read |  |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Payment Method](actions/new-action1.md) | read |  |
| [Retrieve Payment Method sync](actions/retrieve-payment-method-sync.md) | read |  |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [List Prices](actions/list-prices.md) | read |  |
| [Retrieve Price](actions/retrieve-price.md) | read |  |
| [Search Prices](actions/search-prices.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |
| [List Products](actions/list-products.md) | read |  |
| [Search Products](actions/search-products.md) | read |  |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [List Refunds](actions/list-refunds.md) | read |  |
| [Retrieve Refund](actions/retrieve-refund.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | delete | Cancels an existing subscription in Stripe. |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Stripe. |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Retrieve Subscription](actions/retrieve-subscription.md) | read | Retrieves a subscription from your Stripe account. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Stripe. |

### Subscription Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscription Schedules](actions/list-subscription-schedules.md) | read |  |
| [Retrieve Subscription Schedule](actions/retrieve-subscription-schedule.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Payment Intent](actions/cancel-payment-intent.md) | update | Cancels an existing payment intent in Stripe. |
| [Capture Payment Intent](actions/capture-payment-intent.md) | update | Captures an existing payment intent in Stripe. |
| [Confirm Payment Intent](actions/confirm-payment-intent.md) | update | Confirms an existing payment intent in Stripe. |
| [Create Payment Intent](actions/create-payment-intent.md) | create | Creates a new payment intent in Stripe. |
| [Get Payment Intent](actions/get-payment-intent.md) | read | Retrieves a payment intent from your Stripe account. |
| [Get Payment Intent sync](actions/get-payment-intent-sync.md) | read |  |
| [List Payment Intents](actions/list-payment-intents.md) | read | Retrieves payment intents from your Stripe account. |
| [Search Payment Intents](actions/search-payment-intents.md) | read | Finds payment intents in Stripe by search query. |

