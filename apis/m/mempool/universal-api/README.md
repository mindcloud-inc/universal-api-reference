# <img src="https://images.mindcloud.co/apps/icons/mempool_1778000616349.png" alt="Mempool logo" width="28" height="28"> Mempool: Universal API

Explore Bitcoin blockchain, mempool, fee, mining, address, transaction, and block data using the public Mempool API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mempool/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mempool.space
- **Vendor API docs:** https://mempool.space/docs/api/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Address Summary](actions/get-address-summary.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-address-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

## Actions (24)

### Address Mempool Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Address Mempool Transactions](actions/list-address-mempool-transactions.md) | read | Retrieves unconfirmed transaction history for an address from Mempool. |

### Address Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Address Transactions](actions/list-address-transactions.md) | read | Retrieves transaction history for an address from Mempool. |

### Bitcoin Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Summary](actions/get-address-summary.md) | read | Retrieves summary details for an address from Mempool. |

### Bitcoin Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bitcoin Prices](actions/get-bitcoin-prices.md) | read | Retrieves Bitcoin price data from Mempool. |

### Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block](actions/get-block.md) | read | Retrieves details about a block from Mempool. |
| [List Recent Blocks](actions/list-recent-blocks.md) | read | Retrieves recent blocks with fee and mining details from Mempool. |

### Block Hash

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tip Hash](actions/get-tip-hash.md) | read | Retrieves the current block hash from Mempool. |

### Block Header

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Header](actions/get-block-header.md) | read | Retrieves a block header from Mempool. |

### Block Height

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tip Height](actions/get-tip-height.md) | read | Retrieves the current block height from Mempool. |

### Block Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Status](actions/get-block-status.md) | read | Retrieves the confirmation status of a block from Mempool. |

### Block Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Block Transactions](actions/list-block-transactions.md) | read | Retrieves transactions from a block in Mempool. |

### Difficulty Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Difficulty Adjustment](actions/get-difficulty-adjustment.md) | read | Retrieves difficulty adjustment details from Mempool. |

### Mempool Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mempool Summary](actions/get-mempool-summary.md) | read | Retrieves current mempool backlog statistics from Mempool. |

### Mempool Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Recent Mempool Transactions](actions/list-recent-mempool-transactions.md) | read | Retrieves recent mempool transactions from Mempool. |

### Mining Hashrate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mining Hashrate](actions/get-mining-hashrate.md) | read | Retrieves network hashrate and difficulty from Mempool. |

### Mining Pool

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mining Pool](actions/get-mining-pool.md) | read | Retrieves mining pool details from Mempool. |
| [List Mining Pools](actions/list-mining-pools.md) | read | Retrieves mining pools from Mempool for a time period. |

### Recommended Fees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recommended Fees](actions/get-recommended-fees.md) | read | Retrieves recommended transaction fees from Mempool. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves full transaction details from Mempool. |

### Transaction Hex

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Hex](actions/get-transaction-hex.md) | read | Retrieves a transaction serialized as hex from Mempool. |

### Transaction Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Transaction ID at Index](actions/get-block-transaction-id-at-index.md) | read | Retrieves a block transaction ID from Mempool by index. |
| [List Block Transaction IDs](actions/list-block-transaction-ids.md) | read | Retrieves all transaction IDs for a block from Mempool. |
| [List Mempool Transaction IDs](actions/list-mempool-transaction-ids.md) | read | Retrieves all mempool transaction IDs from Mempool. |

### Transaction Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Status](actions/get-transaction-status.md) | read | Retrieves transaction confirmation status from Mempool. |

