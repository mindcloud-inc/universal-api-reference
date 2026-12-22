# <img src="https://images.mindcloud.co/apps/icons/global-payments-1_1776102825115.png" alt="Global Payments WebPay logo" width="28" height="28"> Global Payments WebPay: Universal API

Global Payments WebPay wrapper for REST API operations across transactions, payment methods, payers, disputes, settlement reporting, merchants, accounts, links, orders, funds, and transfers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/globalPaymentsWebPay/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.globalpayments.com/
- **Vendor API docs:** https://developer.globalpayments.com/docs/integration-options/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalPaymentsWebPay/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Link](actions/create-link.md) | create | Creates a payment link in Global Payments WebPay. |
| [Get Link](actions/get-link.md) | read | Retrieves a payment link from Global Payments WebPay. |
| [List Links](actions/list-links.md) | read | Retrieves payment links from Global Payments WebPay. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Merchant](actions/get-merchant.md) | read | Retrieves a merchant from Global Payments WebPay. |
| [List Merchants](actions/list-merchants.md) | read | Retrieves merchants from Global Payments WebPay. |

### CRM Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Global Payments WebPay. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Global Payments WebPay. |
| [Update Account](actions/update-account.md) | update | Updates an account in Global Payments WebPay. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payer](actions/create-payer.md) | create | Creates a payer in Global Payments WebPay. |
| [Delete Payer](actions/delete-payer.md) | delete | Deletes a payer from Global Payments WebPay. |
| [Get Payer](actions/get-payer.md) | read | Retrieves a payer from Global Payments WebPay. |
| [List Payers](actions/list-payers.md) | read | Retrieves payers from Global Payments WebPay. |
| [Update Payer](actions/update-payer.md) | update | Updates a payer in Global Payments WebPay. |

### Disputes

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Dispute](actions/accept-dispute.md) | update | Updates a dispute by accepting it in Global Payments WebPay. |
| [Challenge Dispute](actions/challenge-dispute.md) | update | Updates a dispute by challenging it in Global Payments WebPay. |
| [Get Dispute](actions/get-dispute.md) | read | Retrieves a dispute from Global Payments WebPay. |
| [List Disputes](actions/list-disputes.md) | read | Retrieves disputes from Global Payments WebPay. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Method](actions/create-payment-method.md) | create | Creates a payment method in Global Payments WebPay. |
| [Create Verification](actions/create-verification.md) | create | Creates a payment method verification in Global Payments WebPay. |
| [Delete Payment Method](actions/delete-payment-method.md) | delete | Deletes a payment method from Global Payments WebPay. |
| [Detokenize Payment Method](actions/detokenize-payment-method.md) | read | Retrieves detokenized payment method details from Global Payments WebPay. |
| [Get Payment Method](actions/get-payment-method.md) | read | Retrieves a payment method from Global Payments WebPay. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from Global Payments WebPay. |
| [Search Payment Methods](actions/search-payment-methods.md) | read | Finds payment methods in Global Payments WebPay by search criteria. |
| [Update Payment Method](actions/update-payment-method.md) | update | Updates a payment method in Global Payments WebPay. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Summary Report](actions/get-transaction-summary-report.md) | read | Retrieves a transaction summary report from Global Payments WebPay. |

### Settlements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settlement Deposit](actions/get-settlement-deposit.md) | read | Retrieves a settlement deposit from Global Payments WebPay. |
| [List Settled Disputes](actions/list-settled-disputes.md) | read | Retrieves settled disputes from Global Payments WebPay. |
| [List Settled Transactions](actions/list-settled-transactions.md) | read | Retrieves settled transactions from Global Payments WebPay. |
| [List Settlement Deposits](actions/list-settlement-deposits.md) | read | Retrieves settlement deposits from Global Payments WebPay. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Adjust Transaction](actions/adjust-transaction.md) | update | Updates a transaction by adjusting it in Global Payments WebPay. |
| [Capture Sale Transaction](actions/capture-sale-transaction.md) | update | Updates a sale transaction by capturing it in Global Payments WebPay. |
| [Confirm Transaction](actions/confirm-transaction.md) | update | Updates a transaction by confirming it in Global Payments WebPay. |
| [Create Sale Or Refund Transaction](actions/create-sale-or-refund-transaction.md) | create | Creates a sale or refund transaction in Global Payments WebPay. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Global Payments WebPay. |
| [Increment Transaction](actions/increment-transaction.md) | update | Updates a transaction by incrementing it in Global Payments WebPay. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Global Payments WebPay. |
| [Reauthorize Transaction](actions/reauthorize-transaction.md) | update | Updates a transaction by reauthorizing it in Global Payments WebPay. |
| [Refund Sale Transaction](actions/refund-sale-transaction.md) | create | Creates a refund for a sale transaction in Global Payments WebPay. |
| [Reverse Transaction](actions/reverse-transaction.md) | update | Updates a transaction by reversing it in Global Payments WebPay. |

