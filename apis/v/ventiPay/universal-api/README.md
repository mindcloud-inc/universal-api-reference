# <img src="https://images.mindcloud.co/apps/icons/venti-pay_1774299187193.png" alt="VentiPay logo" width="28" height="28"> VentiPay: Universal API

Manage payments, subscriptions, customers, and payment methods

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ventiPay/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ventipay.com
- **Vendor API docs:** https://docs.ventipay.com/docs/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Balance](actions/get-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ventiPay/actions/get-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from VentiPay. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from VentiPay. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in VentiPay. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from VentiPay. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves the current merchant balance from VentiPay. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from VentiPay. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from VentiPay. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts from VentiPay. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [List Plans](actions/list-plans.md) | read | Retrieves plans from VentiPay. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from VentiPay. |

