# <img src="https://images.mindcloud.co/apps/icons/id-fq1u-huqa-1773340552301_1773340558571.png" alt="GoCardless logo" width="28" height="28"> GoCardless: Universal API

Collect payments, manage mandates, and track billing events

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goCardless/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://gocardless.com
- **Vendor API docs:** https://developer.gocardless.com/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Billing Request](actions/get-billing-request.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCardless/actions/get-billing-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "billingRequestId": "string"
  }
}'
```

## Actions (27)

### Billing Request

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Billing Request](actions/cancel-billing-request.md) | update | Cancels an existing billing request in GoCardless. |
| [Collect Billing Request Customer Details](actions/collect-billing-request-customer-details.md) | update | Collects customer details for a GoCardless billing request. |
| [Create Billing Request](actions/create-billing-request.md) | create | Creates a new billing request in GoCardless. |
| [Get Billing Request](actions/get-billing-request.md) | read | Retrieves a single billing request from GoCardless. |
| [List Billing Requests](actions/list-billing-requests.md) | read | Finds billing requests in your GoCardless account. |

### Billing Request Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billing Request Flow](actions/create-billing-request-flow.md) | create | Creates a new billing request flow in GoCardless. |
| [Initialise Billing Request Flow](actions/initialise-billing-request-flow.md) | update | Initialises a GoCardless billing request flow. |

### Creditor

| Action | Operation | Description |
| --- | --- | --- |
| [List Creditors](actions/list-creditors.md) | read | Finds creditors in your GoCardless account. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in GoCardless. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a single customer from GoCardless. |
| [List Customers](actions/list-customers.md) | read | Finds customers in your GoCardless account. |

### Customer Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Bank Account](actions/create-customer-bank-account.md) | create | Creates a new customer bank account in GoCardless. |
| [List Customer Bank Accounts](actions/list-customer-bank-accounts.md) | read | Finds customer bank accounts in GoCardless. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves a single event from GoCardless. |
| [List Events](actions/list-events.md) | read | Finds events in your GoCardless account. |

### Mandate

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Mandate](actions/cancel-mandate.md) | update | Cancels an existing mandate in GoCardless. |
| [Create Mandate](actions/create-mandate.md) | create | Creates a new mandate in GoCardless. |
| [Get Mandate](actions/get-mandate.md) | read | Retrieves a single mandate from GoCardless. |
| [List Mandates](actions/list-mandates.md) | read | Finds mandates in your GoCardless account. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Payment](actions/cancel-payment.md) | update | Cancels an existing payment in GoCardless. |
| [Create Payment](actions/create-payment.md) | create | Creates a new payment in GoCardless. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a single payment from GoCardless. |
| [List Payments](actions/list-payments.md) | read | Finds payments in your GoCardless account. |
| [Retry Payment](actions/retry-payment.md) | update | Retries an existing payment in GoCardless. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [List Refunds](actions/list-refunds.md) | read | Finds refunds in your GoCardless account. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in GoCardless. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Finds subscriptions in your GoCardless account. |

