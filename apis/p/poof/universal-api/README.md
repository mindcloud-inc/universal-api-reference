# <img src="https://images.mindcloud.co/apps/icons/poof_1774983240301.png" alt="Poof logo" width="28" height="28"> Poof: Universal API

Create wallets, fetch crypto prices, and manage crypto payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/poof/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.poof.io
- **Vendor API docs:** https://docs.poof.io/reference/poof-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Fetch Price](actions/fetch-price.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crypto": "bitcoin"
  }
}'
```

## Actions (18)

### Ach Debit

| Action | Operation | Description |
| --- | --- | --- |
| [Create ACH Debit](actions/create-ach-debit.md) | create | Creates a new ACH debit in Poof. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Check Balance](actions/check-balance.md) | read | Retrieves wallet balance details from Poof. |

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Charge](actions/create-charge.md) | create | Creates a new fiat charge in Poof. |

### Checkout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout](actions/create-checkout.md) | create | Creates a new checkout in Poof. |

### Deposit Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deposit Address](actions/create-deposit-address.md) | create | Creates a new deposit address in Poof. |

### Gas Price

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Gas Price](actions/fetch-gas-price.md) | read | Retrieves current gas price data from Poof. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new fiat invoice in Poof. |

### Payment Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Link](actions/create-payment-link.md) | create | Creates a new payment link in Poof. |

### Price

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Price](actions/fetch-price.md) | read | Retrieves a price quote from Poof. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Product](actions/fetch-product.md) | read | Retrieves product details from the Poof API. |

### Smart Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Smart Contracts](actions/fetch-smart-contracts.md) | read |  |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Transaction](actions/fetch-transaction.md) | read | Retrieves a transaction record from Poof. |
| [Send Transaction](actions/send-transaction.md) | create | Creates a new payout transaction in Poof. |
| [Transaction Query](actions/transaction-query.md) | read | Retrieves transaction query results from Poof. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch All Transactions](actions/fetch-all-transactions.md) | read | Retrieves all transaction records from Poof. |

### Transfer Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Transfer Status](actions/check-transfer-status.md) | read | Retrieves ACH transfer status from Poof. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Wallet](actions/create-a-wallet.md) | create | Creates a new wallet in Poof. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Receive Notifications](actions/receive-notifications.md) | create | Creates a new webhook in Poof. |

