# <img src="https://images.mindcloud.co/apps/icons/torque-icon_1776367021740.png" alt="Torque logo" width="28" height="28"> Torque: Universal API

Torque provides crypto checkout, product checkout links, wallet analytics, routing, and business API tools for merchants and crypto applications.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/torque/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://torque.fi/
- **Vendor API docs:** https://docs.torque.fi/business/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Products](actions/get-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Aave Market

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aave Markets](actions/get-aave-markets.md) | read |  |

### Approval Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enso Approval Transaction](actions/get-enso-approval-transaction.md) | read |  |

### Assistant Message

| Action | Operation | Description |
| --- | --- | --- |
| [Chat With Assistant](actions/chat-with-assistant.md) | create |  |

### Checkout Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Checkout Link](actions/generate-checkout-link.md) | create |  |

### Checkout Session

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Checkout Session](actions/generate-checkout-session.md) | create |  |

### Network

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enso Networks](actions/get-enso-networks.md) | read |  |

### Non Tokenized Position

| Action | Operation | Description |
| --- | --- | --- |
| [Get Non Tokenized Positions](actions/get-non-tokenized-positions.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Status](actions/get-order-status.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read |  |
| [Get Products](actions/get-products.md) | read |  |

### Subscription Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Products](actions/get-subscription-products.md) | read |  |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enso Tokens](actions/get-enso-tokens.md) | read |  |

### Token Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enso Balances](actions/get-enso-balances.md) | read |  |

### Token Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Token Prices](actions/get-token-prices.md) | read |  |

### Token Price History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Moralis Token Price History](actions/get-moralis-token-price-history.md) | read |  |
| [Get Token Price History](actions/get-token-price-history.md) | read |  |

### Tokenized Position

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tokenized Positions](actions/get-tokenized-positions.md) | read |  |

### Top Gaining Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Top Gaining Tokens](actions/get-top-gaining-tokens.md) | read |  |

### Trade Route

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enso Routes](actions/get-enso-routes.md) | read |  |

### Trending Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trending Tokens](actions/get-trending-tokens.md) | read |  |

### Wallet Pnl

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet PnL](actions/get-wallet-pnl.md) | read |  |

### Wallet Token Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Moralis Balances](actions/get-moralis-balances.md) | read |  |

### Wallet Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet History](actions/get-wallet-history.md) | read |  |

