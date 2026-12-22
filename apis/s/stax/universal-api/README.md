# <img src="https://images.mindcloud.co/apps/icons/images-6_1774366084506.png" alt="Stax logo" width="28" height="28"> Stax: Universal API

Stax is a payments platform for processing merchant payments, customers, transactions, invoices, payment methods, and related billing workflows through the Stax Pay API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stax/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://staxpayments.com
- **Vendor API docs:** https://docs.staxpayments.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stax/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Ach Rejection Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statement ACH Rejections](actions/get-statement-ach-rejections.md) | read | Retrieves statement ACH rejections from Stax. |

### Card Processing Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statement Card Processing](actions/get-statement-card-processing.md) | read | Retrieves statement card processing totals from Stax. |

### Card Type Volume Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statement Volumes by Card Type](actions/get-statement-volumes-by-card-type.md) | read | Retrieves statement volumes by card type from Stax. |

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Charge Payment Method](actions/charge-payment-method.md) | create | Charges a payment method in Stax. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in Stax. |
| [Delete Customer](actions/delete-customer.md) | delete | Soft deletes a customer from Stax. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Stax. |
| [Update Customer](actions/update-customer.md) | update | Updates a customer in Stax. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Stax. |

### Daily Sales

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Sales](actions/get-daily-sales.md) | read | Retrieves daily sales totals from Stax. |

### Deposit Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deposit Details](actions/get-deposit-details.md) | read | Retrieves details for a deposit in Stax. |
| [List Deposits](actions/list-deposits.md) | read | Retrieves deposits from Stax. |

### Dispute Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statement Disputes](actions/get-statement-disputes.md) | read | Retrieves statement disputes from Stax. |

### Funding Instructions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Funding Instructions](actions/get-transaction-funding-instructions.md) | read | Retrieves funding instructions for a transaction in Stax. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from Stax. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Stax. |

### Merchant Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get User and Team Info](actions/get-user-and-team-info.md) | read | Retrieves your user and team details from Stax. |

### Payment Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a payment link in Stax. |
| [Delete Payment Link](actions/delete-payment-link.md) | delete | Deletes a payment link from Stax. |
| [Get Payment Link](actions/get-payment-link.md) | read | Retrieves a payment link from Stax. |
| [Get Payment Link Active Status](actions/get-payment-link-active-status.md) | read | Retrieves a payment link's active status in Stax. |
| [List Payment Links](actions/list-payment-links.md) | read | Retrieves payment links from Stax. |
| [Update Payment Link](actions/update-payment-link.md) | update | Updates or deactivates a payment link in Stax. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card Payment Method](actions/create-card-payment-method.md) | create | Creates a card payment method in Stax. |
| [Delete Payment Method](actions/delete-payment-method.md) | delete | Deletes a payment method from Stax. |
| [Get Payment Method](actions/get-payment-method.md) | read | Retrieves a payment method from Stax. |
| [List Customer Payment Methods](actions/list-customer-payment-methods.md) | read | Retrieves a customer's payment methods from Stax. |
| [List Merchant Payment Methods](actions/list-merchant-payment-methods.md) | read | Retrieves merchant payment methods from Stax. |
| [Update Payment Method](actions/update-payment-method.md) | update | Updates a payment method in Stax. |
| [Verify Payment Method](actions/verify-payment-method.md) | create | Verifies a payment method in Stax. |

### Refund Adjustment Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statement Refunds and Adjustments](actions/get-statement-refunds-and-adjustments.md) | read | Retrieves statement refunds and adjustments from Stax. |

### Statement Fees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statement Fees](actions/get-statement-fees.md) | read | Retrieves statement fee details from Stax. |

### Surcharge Review

| Action | Operation | Description |
| --- | --- | --- |
| [Review Transaction Surcharge](actions/review-transaction-surcharge.md) | read | Calculates surcharge details for a transaction in Stax. |

### Surcharging Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statement Surcharging](actions/get-statement-surcharging.md) | read | Retrieves statement surcharging totals from Stax. |

### Team Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Summary](actions/get-team-summary.md) | read | Retrieves team summary statistics from Stax. |

### Team User

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Users](actions/list-team-users.md) | read | Retrieves team users from Stax. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Capture Pre-Auth Transaction](actions/capture-pre-auth-transaction.md) | update | Captures a pre-authorized transaction in Stax. |
| [Get Related Transactions](actions/get-related-transactions.md) | read | Retrieves related transactions for a transaction in Stax. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Stax. |
| [Void or Refund Transaction](actions/void-or-refund-transaction.md) | create | Voids or refunds a transaction in Stax. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Stax. |

