# <img src="https://images.mindcloud.co/apps/icons/escrowcom_1776265582362.png" alt="Escrow.com logo" width="28" height="28"> Escrow.com: Universal API

Create, fund, and manage escrow transactions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/escrowcom/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.escrow.com
- **Vendor API docs:** https://www.escrow.com/api/docs/basics

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Customer](actions/get-current-customer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/escrowcom/actions/get-current-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Buyer Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Post Buyer Payment Details](actions/post-buyer-payment-details.md) | create | Submits buyer payment details in Escrow.com. |

### Check Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Check Details](actions/get-check-details.md) | read | Retrieves check payment details from Escrow.com. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Escrow.com. |
| [Get Current Customer](actions/get-current-customer.md) | read | Retrieves current customer details from Escrow.com. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Escrow.com. |
| [Update Current Customer](actions/update-current-customer.md) | update | Updates the current customer in Escrow.com. |

### Disbursement Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Disbursement Methods](actions/get-transaction-disbursement-methods.md) | read | Retrieves transaction disbursement methods from Escrow.com. |
| [Patch Transaction Disbursement Method](actions/patch-transaction-disbursement-method.md) | update | Updates a transaction disbursement method in Escrow.com. |

### Landing Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Milestone Item Web URL](actions/get-milestone-item-web-url.md) | read | Retrieves a milestone item web URL from Escrow.com. |
| [Get PayPal Landing URL](actions/get-paypal-landing-url.md) | read | Retrieves a PayPal landing URL from Escrow.com. |
| [Get Transaction Web URL](actions/get-transaction-web-url.md) | read | Retrieves a transaction web URL from Escrow.com. |

### Milestone Item

| Action | Operation | Description |
| --- | --- | --- |
| [Perform Milestone Item Action](actions/perform-milestone-item-action.md) | update | Performs a milestone item action in Escrow.com. |

### Partner Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Partner Customers](actions/list-partner-customers.md) | read | Retrieves partner customers from Escrow.com. |

### Partner Report

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Partner Report](actions/generate-partner-report.md) | create | Creates a partner report in Escrow.com. |

### Partner Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Partner Transactions](actions/list-partner-transactions.md) | read | Retrieves partner transactions from Escrow.com. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Payment Methods](actions/get-transaction-payment-methods.md) | read | Retrieves transaction payment methods from Escrow.com. |
| [Select Payment Method](actions/select-payment-method.md) | create | Selects a transaction payment method in Escrow.com. |

### Timeline Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Timeline Entries](actions/get-transaction-timeline-entries.md) | read | Retrieves transaction timeline entries from Escrow.com. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | Creates a new transaction in Escrow.com. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Escrow.com. |
| [Get Transaction by Reference](actions/get-transaction-by-reference.md) | read | Retrieves a transaction from Escrow.com by reference. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transaction records from Escrow.com. |
| [Perform Transaction Action](actions/perform-transaction-action.md) | update | Performs a transaction action in Escrow.com. |

### Wire Transfer Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wire Transfer Details](actions/get-wire-transfer-details.md) | read | Retrieves wire transfer details from Escrow.com. |

