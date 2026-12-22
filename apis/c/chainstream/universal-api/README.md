# <img src="https://images.mindcloud.co/apps/icons/chainstream_1775838221308.png" alt="Chainstream logo" width="28" height="28"> Chainstream: Universal API

Analyze blockchain, token, wallet, trade, and compliance data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chainstream/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://chainstream.io
- **Vendor API docs:** https://docs.chainstream.io/en/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Blockchains](actions/list-blockchains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chainstream/actions/list-blockchains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Blockchain

| Action | Operation | Description |
| --- | --- | --- |
| [List Blockchains](actions/list-blockchains.md) | read | Retrieves supported blockchains from Chainstream. |

### Dex Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get DEX Quote](actions/get-dex-quote.md) | read | Retrieves a DEX quote from Chainstream. |

### Dex Route

| Action | Operation | Description |
| --- | --- | --- |
| [Build DEX Route](actions/build-dex-route.md) | read | Calculates the best DEX swap route in Chainstream. |

### Dex Swap

| Action | Operation | Description |
| --- | --- | --- |
| [Execute DEX Swap](actions/execute-dex-swap.md) | create | Creates a DEX swap transaction in Chainstream. |

### Latest Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Block](actions/get-latest-block.md) | read | Retrieves the latest blockchain block from Chainstream. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Get Token Metadata](actions/batch-get-token-metadata.md) | read | Retrieves token metadata in bulk from Chainstream. |
| [Get Token Creation](actions/get-token-creation.md) | read | Retrieves token creation details from Chainstream. |
| [Get Token Detail](actions/get-token-detail.md) | read | Retrieves token details from Chainstream. |
| [Get Token Holders](actions/get-token-holders.md) | read | Retrieves token holders from Chainstream. |
| [Get Token Metadata](actions/get-token-metadata.md) | read | Retrieves token metadata from Chainstream. |
| [Get Token Pools](actions/get-token-pools.md) | read | Retrieves token pools from Chainstream. |
| [Get Token Security](actions/get-token-security.md) | read | Retrieves token security details from Chainstream. |
| [Get Token Stats](actions/get-token-stats.md) | read | Retrieves token stats from Chainstream. |
| [List Tokens](actions/list-tokens.md) | read | Retrieves tokens for a blockchain from Chainstream. |
| [Search Tokens](actions/search-tokens.md) | read | Finds tokens in Chainstream by search query. |

### Token Ranking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Final Stretch Tokens](actions/get-final-stretch-tokens.md) | read | Retrieves final stretch tokens from Chainstream. |
| [Get Hot Tokens](actions/get-hot-tokens.md) | read | Retrieves hot tokens from Chainstream. |
| [Get Migrated Tokens](actions/get-migrated-tokens.md) | read | Retrieves migrated tokens from Chainstream. |
| [Get New Tokens](actions/get-new-tokens.md) | read | Retrieves new tokens from Chainstream. |

### Wallet Net Worth

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Net Worth](actions/get-wallet-net-worth.md) | read | Retrieves wallet net worth from Chainstream. |

### Wallet Net Worth Detail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Net Worth Details](actions/get-wallet-net-worth-details.md) | read | Retrieves wallet net worth details from Chainstream. |

### Wallet Pnl

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Wallet PnL](actions/calculate-wallet-pnl.md) | create | Calculates wallet token PnL in Chainstream. |
| [Get Wallet PnL](actions/get-wallet-pnl.md) | read | Retrieves wallet PnL from Chainstream. |

### Wallet Pnl Detail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet PnL Details](actions/get-wallet-pnl-details.md) | read | Retrieves wallet PnL details from Chainstream. |

### Wallet Token Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Token Balances](actions/get-wallet-token-balances.md) | read | Retrieves wallet token balances from Chainstream. |

### Wallet Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Transfers](actions/get-wallet-transfers.md) | read | Retrieves wallet transfers from Chainstream. |

### Wallet Transfer Total

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Transfer Total](actions/get-wallet-transfer-total.md) | read | Retrieves wallet transfer totals from Chainstream. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create | Creates a webhook endpoint in Chainstream. |
| [Get Webhook Endpoint](actions/get-webhook-endpoint.md) | read | Retrieves a webhook endpoint from Chainstream. |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves webhook endpoints from Chainstream. |
| [Update Webhook Endpoint](actions/update-webhook-endpoint.md) | update | Updates a webhook endpoint in Chainstream. |

