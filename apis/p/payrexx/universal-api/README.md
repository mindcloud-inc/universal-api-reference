# <img src="https://images.mindcloud.co/apps/icons/payrexx_1775671834583.png" alt="Payrexx logo" width="28" height="28"> Payrexx: Universal API

Payrexx is a payments platform for managing gateways, transactions, subscriptions, invoices, paylinks, payouts, and POS payment flows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/payrexx/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://payrexx.com/
- **Vendor API docs:** https://developers.payrexx.com/reference/rest-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Designs](actions/list-designs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/list-designs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Design

| Action | Operation | Description |
| --- | --- | --- |
| [Get Design](actions/get-design.md) | read | Retrieves a design from Payrexx. |
| [List Designs](actions/list-designs.md) | read | Retrieves designs from Payrexx. |

### Gateway

| Action | Operation | Description |
| --- | --- | --- |
| [Create Gateway](actions/create-gateway.md) | create | Creates a gateway in Payrexx. |
| [Delete Gateway](actions/delete-gateway.md) | delete | Deletes a gateway from Payrexx. |
| [Get Gateway](actions/get-gateway.md) | read | Retrieves a gateway from Payrexx. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in Payrexx. |
| [Delete Invoice](actions/delete-invoice.md) | delete | Deletes an invoice from Payrexx. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Payrexx. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Payrexx. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an invoice in Payrexx. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Helper Create Design](actions/helper-create-design.md) | create | Creates a design in Payrexx. |

### Paylink

| Action | Operation | Description |
| --- | --- | --- |
| [Create Paylink](actions/create-paylink.md) | create | Creates a paylink in Payrexx. |
| [Delete Paylink](actions/delete-paylink.md) | delete | Deletes a paylink from Payrexx. |
| [Get Paylink](actions/get-paylink.md) | read | Retrieves a paylink from Payrexx. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Method](actions/get-payment-method.md) | read | Retrieves a payment method from Payrexx. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves active payment methods from Payrexx. |

### Payment Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Providers](actions/list-payment-providers.md) | read | Retrieves payment providers from Payrexx. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Manual Payout](actions/create-manual-payout.md) | create | Creates a manual payout in Payrexx. |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts from Payrexx. |

### Qr Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create QR Code](actions/create-qr-code.md) | create | Creates a QR code in Payrexx. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a subscription in Payrexx. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Payrexx. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Waiting Transaction](actions/cancel-waiting-transaction.md) | update | Cancels a waiting transaction in Payrexx. |
| [Capture Transaction](actions/capture-transaction.md) | update | Captures a transaction in Payrexx. |
| [Charge Pre-Authorized Reserved Transaction](actions/charge-pre-authorized-reserved-transaction.md) | update | Charges a pre-authorized or reserved transaction in Payrexx. |
| [Delete Reserved Transaction](actions/delete-reserved-transaction.md) | delete | Deletes a reserved transaction from Payrexx. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Payrexx. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Payrexx. |
| [Pre-Authorize Tokenization](actions/pre-authorize-tokenization.md) | create | Pre-authorizes a tokenization in Payrexx. |
| [Refund Transaction](actions/refund-transaction.md) | update | Refunds a transaction in Payrexx. |
| [Send Mail Receipt](actions/send-mail-receipt.md) | update | Sends a transaction receipt email from Payrexx. |
| [Update Pre-Authorization Tokenization Contact Details](actions/update-pre-authorization-tokenization-contact-details.md) | update | Updates pre-authorization or tokenization contact details in Payrexx. |
| [Update Tokenization](actions/update-tokenization.md) | update | Updates a tokenization in Payrexx. |

