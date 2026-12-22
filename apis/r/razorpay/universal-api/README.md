# <img src="https://images.mindcloud.co/apps/icons/razorpay_1773345944567.png" alt="Razorpay logo" width="28" height="28"> Razorpay: Universal API

Accept, capture, refund, and reconcile payments with Razorpay APIs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/razorpay/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://razorpay.com/
- **Vendor API docs:** https://razorpay.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Dispute](actions/get-dispute.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/get-dispute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (24)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Razorpay. |
| [List Customers](actions/list-customers.md) | read | Retrieves all customer records from Razorpay. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Razorpay. |

### Disputes

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Dispute](actions/accept-dispute.md) | update | Accepts a dispute in Razorpay as lost. |
| [Get Dispute](actions/get-dispute.md) | read | Retrieves a dispute from Razorpay by ID. |
| [List Disputes](actions/list-disputes.md) | read | Retrieves all dispute records from Razorpay. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Razorpay. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Razorpay by ID. |
| [List Orders](actions/list-orders.md) | read | Retrieves all order records from Razorpay. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Payment](actions/capture-payment.md) | update | Captures an authorized payment in Razorpay. |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a new payment link in Razorpay. |
| [Get Payment](actions/get-payment.md) | read | Retrieves a payment from Razorpay by ID. |
| [Get Payment Card Details](actions/get-payment-card-details.md) | read | Retrieves card details for a payment from Razorpay. |
| [Get Payment Link](actions/get-payment-link.md) | read | Retrieves a payment link from Razorpay by ID. |
| [List Order Payments](actions/list-order-payments.md) | read | Retrieves payments for a specific order from Razorpay. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves payment link records from Razorpay. |
| [List Payments](actions/list-payments.md) | read | Retrieves all payment records from Razorpay. |
| [Update Payment Link](actions/update-payment-link.md) | update | Updates an existing payment link in Razorpay. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Refund](actions/create-payment-refund.md) | create | Creates a refund for a payment in Razorpay. |
| [Get Refund](actions/get-refund.md) | read | Retrieves a refund from Razorpay by ID. |
| [List Payment Refunds](actions/list-payment-refunds.md) | read | Retrieves refunds for a specific payment from Razorpay. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves all refund records from Razorpay. |

### Settlements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settlement](actions/get-settlement.md) | read | Retrieves a settlement from Razorpay by ID. |
| [List Settlements](actions/list-settlements.md) | read | Retrieves all settlement records from Razorpay. |

