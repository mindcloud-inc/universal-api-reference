# Fiserv: Universal API

Manage Fiserv payments, balances, transactions, payouts, and fees

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fiserv/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fiserv.com
- **Vendor API docs:** https://isvportal.fiserv.com/docs/payments-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Banking Hub Access Token](actions/get-banking-hub-access-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiserv/actions/get-banking-hub-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Banking Hub Access Token](actions/get-banking-hub-access-token.md) | read | Retrieves a Banking Hub access token from Fiserv. |

### Business Payout

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Payouts](actions/list-business-payouts.md) | read | Retrieves payouts for a business from Fiserv. |

### Checkout Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout Session](actions/create-checkout-session.md) | create | Creates a checkout session in Fiserv. |
| [Expire Checkout Session](actions/expire-checkout-session.md) | update | Expires a checkout session in Fiserv. |
| [Get Checkout Session](actions/get-checkout-session.md) | read | Retrieves a checkout session from Fiserv. |
| [List Checkout Sessions](actions/list-checkout-sessions.md) | read | Retrieves checkout sessions for an account from Fiserv. |
| [Update Checkout Session](actions/update-checkout-session.md) | update | Updates an existing checkout session in Fiserv. |

### Dispute

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dispute](actions/get-dispute.md) | read | Retrieves detailed dispute information from Fiserv. |
| [List Disputes](actions/list-disputes.md) | read | Retrieves disputes and dispute details from Fiserv. |

### Fee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fee](actions/create-fee.md) | create | Creates a fee for a merchant account in Fiserv. |
| [Get Fee](actions/get-fee.md) | read | Retrieves detailed fee information from Fiserv. |
| [List Fees](actions/list-fees.md) | read | Retrieves fees for a merchant account from Fiserv. |

### Fee Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Refund Adhoc Fee](actions/refund-adhoc-fee.md) | create | Creates a refund for an adhoc fee in Fiserv. |

### Ledger Account Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Ledger Account Balances](actions/fetch-ledger-account-balances.md) | read | Retrieves ledger account balances from Fiserv. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create | Creates a payment for a payment intent in Fiserv. |
| [Get Payment](actions/get-payment.md) | read | Retrieves detailed payment information from Fiserv. |
| [List Payments For Payment Intent](actions/list-payments-for-payment-intent.md) | read | Retrieves payments for a payment intent from Fiserv. |

### Payment Intent

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Payment Intent](actions/cancel-payment-intent.md) | update | Cancels a payment intent in Fiserv. |
| [Capture Payment Intent](actions/capture-payment-intent.md) | update | Captures a payment intent in Fiserv. |
| [Create Payment Intent](actions/create-payment-intent.md) | create | Creates a payment intent in Fiserv. |
| [Get Payment Intent](actions/get-payment-intent.md) | read | Retrieves a payment intent from Fiserv. |
| [List Payment Intents](actions/list-payment-intents.md) | read | Retrieves payment intents for an account from Fiserv. |
| [Search Payment Intents](actions/search-payment-intents.md) | read | Finds payment intents in Fiserv by filter criteria. |
| [Update Payment Intent](actions/update-payment-intent.md) | update | Updates an existing payment intent in Fiserv. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Method](actions/get-payment-method.md) | read | Retrieves a payment method from Fiserv. |
| [Update Payment Method](actions/update-payment-method.md) | update | Updates an existing payment method in Fiserv. |

### Payment Method Intent

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Payment Method Intent](actions/cancel-payment-method-intent.md) | update | Cancels a payment method intent in Fiserv. |
| [Create Payment Method Intent](actions/create-payment-method-intent.md) | create | Creates a payment method intent in Fiserv. |
| [Get Payment Method Intent](actions/get-payment-method-intent.md) | read | Retrieves a payment method intent from Fiserv. |
| [List Payment Method Intents](actions/list-payment-method-intents.md) | read | Retrieves payment method intents from Fiserv. |
| [Update Payment Method Intent](actions/update-payment-method-intent.md) | update | Updates an existing payment method intent in Fiserv. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payout](actions/get-payout.md) | read | Retrieves detailed payout information from Fiserv. |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts for an account from Fiserv. |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Refund](actions/create-refund.md) | create | Creates a refund for a payment intent in Fiserv. |
| [Get Refund](actions/get-refund.md) | read | Retrieves detailed refund information from Fiserv. |

### Surcharge

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Surcharge](actions/calculate-surcharge.md) | create | Calculates a surcharge for a payment in Fiserv. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves detailed transaction information from Fiserv. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions for an account from Fiserv. |
| [Search Transactions](actions/search-transactions.md) | read | Finds transactions in Fiserv by filter criteria. |

### Transaction Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Transactions](actions/download-transactions.md) | read | Downloads a list of transactions from Fiserv. |

### Unmatched Settlement

| Action | Operation | Description |
| --- | --- | --- |
| [List Unmatched Settlements](actions/list-unmatched-settlements.md) | read | Retrieves unmatched settlements for a partner from Fiserv. |

