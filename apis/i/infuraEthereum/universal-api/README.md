# <img src="https://images.mindcloud.co/apps/icons/a305553a-cc31-41f6-833b-423548d6ac91-2_1777581296015.png" alt="Infura Ethereum logo" width="28" height="28"> Infura Ethereum: Universal API

Access Ethereum JSON-RPC endpoints and manage Infura API keys

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/infuraEthereum/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.infura.io
- **Vendor API docs:** https://docs.metamask.io/services/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Latest Block Number](actions/get-latest-block-number.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infuraEthereum/actions/get-latest-block-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Access List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Access List](actions/create-access-list.md) | read | Retrieves an access list from Infura Ethereum. |

### Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Balance](actions/get-balance.md) | read | Retrieves an address balance from Infura Ethereum. |

### Blob Base Fee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blob Base Fee](actions/get-blob-base-fee.md) | read | Retrieves the blob base fee from Infura Ethereum. |

### Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block By Hash](actions/get-block-by-hash.md) | read | Retrieves a block from Infura Ethereum by hash. |
| [Get Block By Number](actions/get-block-by-number.md) | read | Retrieves a block from Infura Ethereum by number. |

### Block Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Block Number](actions/get-latest-block-number.md) | read | Retrieves the latest block number from Infura Ethereum. |

### Block Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Receipts](actions/get-block-receipts.md) | read | Retrieves block receipts from Infura Ethereum. |

### Block Transaction Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Transaction Count By Number](actions/get-block-transaction-count-by-number.md) | read | Retrieves block transaction count from Infura Ethereum by number. |

### Call Result

| Action | Operation | Description |
| --- | --- | --- |
| [Call Contract](actions/call-contract.md) | read | Retrieves a contract call result from Infura Ethereum. |

### Chain Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chain ID](actions/get-chain-id.md) | read | Retrieves the chain ID from Infura Ethereum. |

### Contract Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contract Code](actions/get-contract-code.md) | read | Retrieves contract code from Infura Ethereum. |

### Fee History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fee History](actions/get-fee-history.md) | read | Retrieves fee history from Infura Ethereum. |

### Gas Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Gas](actions/estimate-gas.md) | read | Retrieves a gas estimate from Infura Ethereum. |

### Gas Price

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gas Price](actions/get-gas-price.md) | read | Retrieves the gas price from Infura Ethereum. |

### Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Logs](actions/get-logs.md) | read | Retrieves logs from Infura Ethereum. |

### Max Priority Fee Per Gas

| Action | Operation | Description |
| --- | --- | --- |
| [Get Max Priority Fee Per Gas](actions/get-max-priority-fee-per-gas.md) | read | Retrieves the max priority fee per gas from Infura Ethereum. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction By Block Number And Index](actions/get-transaction-by-block-number-and-index.md) | read | Retrieves a transaction from Infura Ethereum by block and index. |
| [Get Transaction By Hash](actions/get-transaction-by-hash.md) | read | Retrieves a transaction from Infura Ethereum by hash. |

### Transaction Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Count](actions/get-transaction-count.md) | read | Retrieves an address transaction count from Infura Ethereum. |

### Transaction Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Receipt](actions/get-transaction-receipt.md) | read | Retrieves a transaction receipt from Infura Ethereum. |

