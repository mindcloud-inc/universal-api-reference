# <img src="https://images.mindcloud.co/apps/icons/coin-gate_1775135549564.png" alt="CoinGate logo" width="28" height="28"> CoinGate: Universal API

Accept cryptocurrency payments, manage refunds and billing, run payouts, and inspect ledger activity in CoinGate.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coinGate/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://coingate.com
- **Vendor API docs:** https://developer.coingate.com/reference/cryptocurrency-payment-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Beneficiary

| Action | Operation | Description |
| --- | --- | --- |
| [Create Beneficiary](actions/create-beneficiary.md) | create | Creates a new beneficiary in CoinGate. |
| [Get Beneficiary](actions/get-beneficiary.md) | read | Retrieves a beneficiary from CoinGate by ID. |
| [List Beneficiaries](actions/list-beneficiaries.md) | read | Retrieves beneficiaries from your CoinGate account. |

### Billing Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billing Request](actions/create-billing-request.md) | create | Creates a new billing request in CoinGate. |
| [Get Billing Request](actions/get-billing-request.md) | read | Retrieves a billing request from CoinGate by ID. |
| [List Billing Requests](actions/list-billing-requests.md) | read | Retrieves billing requests from your CoinGate account. |

### Blockchain Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Transaction](actions/get-order-transaction.md) | read | Retrieves a blockchain transaction for a CoinGate order. |
| [List Order Transactions](actions/list-order-transactions.md) | read | Retrieves blockchain transactions for a specific CoinGate order. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billing Contact](actions/create-billing-contact.md) | create | Creates a new billing contact in CoinGate. |
| [Get Billing Contact](actions/get-billing-contact.md) | read | Retrieves a billing contact from CoinGate by ID. |
| [List Billing Contacts](actions/list-billing-contacts.md) | read | Retrieves billing contacts from your CoinGate account. |

### Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversion](actions/create-conversion.md) | create | Creates a new currency conversion in CoinGate. |
| [Get Conversion](actions/get-conversion.md) | read | Retrieves a currency conversion from CoinGate by ID. |
| [List Conversions](actions/list-conversions.md) | read | Retrieves conversions from your CoinGate account. |

### Deposit Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Deposit Currencies](actions/list-supported-deposit-currencies.md) | read | Retrieves supported deposit currencies and platforms from CoinGate. |

### Exchange Rates

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversion Rates](actions/list-conversion-rates.md) | read | Retrieves supported conversion rates from CoinGate. |
| [List Exchange Rates](actions/list-exchange-rates.md) | read | Retrieves current exchange rates from CoinGate. |

### General Ledger Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ledger Transaction](actions/get-ledger-transaction.md) | read | Retrieves a ledger transaction from CoinGate by ID. |
| [List Ledger Transactions](actions/list-ledger-transactions.md) | read | Retrieves ledger transactions from your CoinGate account. |

### Ledger Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ledger Account](actions/get-ledger-account.md) | read | Retrieves a ledger account from CoinGate by ID. |
| [List Ledger Accounts](actions/list-ledger-accounts.md) | read | Retrieves ledger accounts from your CoinGate account. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Checkout](actions/checkout.md) | create | Creates a checkout session for an existing CoinGate order. |
| [Create Order](actions/create-order.md) | create | Creates a new order in CoinGate. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from CoinGate by ID. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from your CoinGate account. |

### Payment Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Payment Currencies](actions/list-supported-payment-currencies.md) | read | Retrieves supported payment currencies from CoinGate. |

### Payout Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Payout Currencies](actions/list-supported-payout-currencies.md) | read | Retrieves supported payout currencies and platforms from CoinGate. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billing Product](actions/create-billing-product.md) | create | Creates a new billing product in CoinGate. |
| [Get Billing Product](actions/get-billing-product.md) | read | Retrieves a billing product from CoinGate by ID. |
| [List Billing Products](actions/list-billing-products.md) | read | Retrieves billing products from your CoinGate account. |

### Refund Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Refund Supported Currencies](actions/list-refund-supported-currencies.md) | read | Retrieves supported refund currencies and platforms from CoinGate. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Refund](actions/create-order-refund.md) | create | Creates a refund for a specific CoinGate order. |
| [Get Order Refund](actions/get-order-refund.md) | read | Retrieves a refund for a specific CoinGate order. |
| [List Order Refunds](actions/list-order-refunds.md) | read | Retrieves refunds for a specific CoinGate order. |
| [List Refunds](actions/list-refunds.md) | read | Retrieves all refunds from your CoinGate account. |

### Send Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Send Request](actions/create-send-request.md) | create | Creates a new send request in CoinGate. |
| [Get Send Request](actions/get-send-request.md) | read | Retrieves a send request from CoinGate by ID. |
| [List Send Requests](actions/list-send-requests.md) | read | Retrieves send requests from your CoinGate account. |

### Withdrawal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Withdrawal](actions/get-withdrawal.md) | read | Retrieves a withdrawal from CoinGate by ID. |
| [List Withdrawals](actions/list-withdrawals.md) | read | Retrieves withdrawals from your CoinGate account. |

