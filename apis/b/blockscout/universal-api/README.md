# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-blockscout-com-48x48_1777044388801.png" alt="Blockscout logo" width="28" height="28"> Blockscout: Universal API

Blockscout PRO API integration for multichain EVM explorer data, including blocks, transactions, addresses, tokens, contracts, stats, and search.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blockscout/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.blockscout.com
- **Vendor API docs:** https://docs.blockscout.com/devs/apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Address Counters](actions/get-address-counters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blockscout/actions/get-address-counters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address_hash_param": "0xfFd12B32d000617551681973911Fd3ad49B89294"
  }
}'
```

## Actions (33)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Counters](actions/get-address-counters.md) | read | Retrieves activity counters for an address from Blockscout. |
| [Get Address Info](actions/get-address-info.md) | read | Retrieves details for an address or contract from Blockscout. |
| [Get Address Logs](actions/get-address-logs.md) | read | Retrieves logs emitted by or involving an address from Blockscout. |
| [Get Address Token Balances](actions/get-address-token-balances.md) | read | Retrieves token balances for an address from Blockscout. |
| [Get Addresses](actions/get-addresses.md) | read | Retrieves native coin holders from Blockscout. |
| [Get Token Holders](actions/get-token-holders.md) | read | Retrieves holders for a token from Blockscout. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Smart Contract](actions/get-smart-contract.md) | read | Retrieves details for a smart contract from Blockscout. |
| [Get Smart Contracts](actions/get-smart-contracts.md) | read | Retrieves verified smart contracts from Blockscout. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Info](actions/get-block-info.md) | read | Retrieves details for a specific block from Blockscout. |
| [Get Blocks](actions/get-blocks.md) | read | Retrieves blockchain block listings from Blockscout. |
| [Get Indexing Status](actions/get-indexing-status.md) | read | Retrieves current indexing status from Blockscout. |
| [Get Main Page Blocks](actions/get-main-page-blocks.md) | read | Retrieves main page blocks from Blockscout. |
| [Get Market Chart](actions/get-market-chart.md) | read | Retrieves market chart data from Blockscout. |
| [Get Stats Counters](actions/get-stats-counters.md) | read | Retrieves current stats counters from Blockscout. |
| [Get Token Info](actions/get-token-info.md) | read | Retrieves details for a token from Blockscout. |
| [Get Tokens](actions/get-tokens.md) | read | Retrieves current token listings from Blockscout. |
| [Get Transactions Chart](actions/get-transactions-chart.md) | read | Retrieves transaction chart data from Blockscout. |
| [Search](actions/search.md) | read | Finds matching addresses, blocks, transactions, tokens, and domains in Blockscout. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Internal Transactions](actions/get-address-internal-transactions.md) | read | Retrieves internal transactions for an address from Blockscout. |
| [Get Address Token Transfers](actions/get-address-token-transfers.md) | read | Retrieves token transfers for an address from Blockscout. |
| [Get Address Transactions](actions/get-address-transactions.md) | read | Retrieves transactions for an address from Blockscout. |
| [Get Block Transactions](actions/get-block-transactions.md) | read | Retrieves transactions for a block from Blockscout. |
| [Get Internal Transactions](actions/get-internal-transactions.md) | read | Retrieves blockchain internal transactions from Blockscout. |
| [Get Main Page Transactions](actions/get-main-page-transactions.md) | read | Retrieves main page transactions from Blockscout. |
| [Get Token Transfers](actions/get-token-transfers.md) | read | Retrieves blockchain token transfers from Blockscout. |
| [Get Token Transfers by Token](actions/get-token-transfers-by-token.md) | read | Retrieves transfers for a token from Blockscout. |
| [Get Transaction Info](actions/get-transaction-info.md) | read | Retrieves a transaction's details from Blockscout. |
| [Get Transaction Internal Transactions](actions/get-transaction-internal-transactions.md) | read | Retrieves internal transactions for a transaction from Blockscout. |
| [Get Transaction Logs](actions/get-transaction-logs.md) | read | Retrieves logs for a transaction from Blockscout. |
| [Get Transaction State Changes](actions/get-transaction-state-changes.md) | read | Retrieves state changes for a transaction from Blockscout. |
| [Get Transaction Summary](actions/get-transaction-summary.md) | read | Retrieves a human-readable transaction summary from Blockscout. |
| [Get Transaction Token Transfers](actions/get-transaction-token-transfers.md) | read | Retrieves token transfers for a transaction from Blockscout. |
| [Get Transactions](actions/get-transactions.md) | read | Retrieves blockchain transaction listings from Blockscout. |

