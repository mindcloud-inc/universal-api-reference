# <img src="https://images.mindcloud.co/apps/icons/monetizze_1774896899328.png" alt="Monetizze logo" width="28" height="28"> Monetizze: Universal API

Manage Monetizze transactions, subscriptions, checkouts, and billing updates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/monetizze/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.monetizze.com.br
- **Vendor API docs:** https://api.monetizze.com.br/2.1/apidoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Calculate Checkout Installments](actions/calculate-checkout-installments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/calculate-checkout-installments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ctk": "string",
    "reference": "string",
    "value": 1,
    "maxInstallments": 1
  }
}'
```

## Actions (9)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Access Token](actions/generate-access-token.md) | read | Retrieves an API access token from Monetizze. |

### Boleto

| Action | Operation | Description |
| --- | --- | --- |
| [Update Boleto Due Date](actions/update-boleto-due-date.md) | update | Updates a boleto due date in Monetizze. |

### Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Save Ecommerce Checkout](actions/save-ecommerce-checkout.md) | create | Creates an ecommerce checkout in Monetizze. |

### Checkout Installment

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Checkout Installments](actions/calculate-checkout-installments.md) | read | Retrieves transparent checkout installment options from Monetizze. |

### Checkout Key

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Checkout Key](actions/generate-checkout-key.md) | read | Retrieves a transparent checkout key from Monetizze. |

### Checkout Order

| Action | Operation | Description |
| --- | --- | --- |
| [Process Transparent Checkout Order](actions/process-transparent-checkout-order.md) | create | Creates a transparent checkout order in Monetizze. |

### Shipment Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Update Sales Tracking](actions/update-sales-tracking.md) | update | Updates sales tracking codes in Monetizze. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Update Subscription Plan](actions/update-subscription-plan.md) | update | Updates an existing subscription plan in Monetizze. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Search Transactions](actions/search-transactions.md) | read | Finds transactions in Monetizze by product, email, date, or status. |

