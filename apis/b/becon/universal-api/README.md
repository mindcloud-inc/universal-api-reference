# <img src="https://images.mindcloud.co/apps/icons/becon_1775842486579.png" alt="Becon logo" width="28" height="28"> Becon: Universal API

Use the Becon crypto payment API to inspect balances, transactions, stores, addresses, currencies, exchange rates, and sandbox test payments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/becon/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bcon.global/
- **Vendor API docs:** https://bcon.global/integrations/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Currencies](actions/list-currencies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/becon/actions/list-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Binance Address](actions/create-binance-address.md) | create | Creates a new Binance payment address in Becon. |
| [Create Bitcoin Address](actions/create-bitcoin-address.md) | create | Creates a new Bitcoin payment address in Becon. |
| [Create Ethereum Address](actions/create-ethereum-address.md) | create | Creates a new Ethereum payment address in Becon. |
| [Create New Address](actions/create-new-address.md) | create | Creates a new payment address in Becon. |
| [Create Tron Address](actions/create-tron-address.md) | create | Creates a new Tron payment address in Becon. |
| [Get Balance](actions/get-balance.md) | read | Retrieves BTC wallet balances from Becon by address. |
| [Get Current Address](actions/get-current-address.md) | read | Retrieves the latest payment address from Becon. |
| [Get Current Binance Address](actions/get-current-binance-address.md) | read | Retrieves the latest Binance payment address from Becon. |
| [Get Current Bitcoin Address](actions/get-current-bitcoin-address.md) | read | Retrieves the latest Bitcoin payment address from Becon. |
| [Get Current Ethereum Address](actions/get-current-ethereum-address.md) | read | Retrieves the latest Ethereum payment address from Becon. |
| [Get Current Tron Address](actions/get-current-tron-address.md) | read | Retrieves the latest Tron payment address from Becon. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create BNB Test Payment](actions/create-bnb-test-payment.md) | create | Creates a BNB test payment in Becon. |
| [Create BTC Test Payment](actions/create-btc-test-payment.md) | create | Creates a Bitcoin test payment in Becon. |
| [Create Test Payment](actions/create-test-payment.md) | create | Creates a test payment in Becon. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Becon by ID. |
| [List Transaction History](actions/list-transaction-history.md) | read | Retrieves BTC transaction history from Becon by address. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get BNB to EUR Rate](actions/get-bnb-to-eur-rate.md) | read | Retrieves the BNB-to-EUR rate from Becon. |
| [Get BTC to EUR Rate](actions/get-btc-to-eur-rate.md) | read | Retrieves the BTC-to-EUR rate from Becon. |
| [Get Currency Rate](actions/get-currency-rate.md) | read | Retrieves a cryptocurrency-to-fiat exchange rate from Becon. |
| [Get ETH to USD Rate](actions/get-eth-to-usd-rate.md) | read | Retrieves the ETH-to-USD rate from Becon. |
| [Get Store Info](actions/get-store-info.md) | read | Retrieves a specific store record from Becon. |
| [Get USDT to USD Rate](actions/get-usdt-to-usd-rate.md) | read | Retrieves the USDT-to-USD rate from Becon. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves available currencies and chains from Becon. |
| [List Stores](actions/list-stores.md) | read | Retrieves created store records from Becon. |

