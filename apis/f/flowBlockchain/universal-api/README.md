# <img src="https://images.mindcloud.co/apps/icons/flow-blockchain_1776173982141.png" alt="Flow Blockchain logo" width="28" height="28"> Flow Blockchain: Universal API

Query Flow blocks, accounts, transactions, events, and EVM data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/flowBlockchain/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://flow.com
- **Vendor API docs:** https://developers.flow.com/http-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Call EVM Contract](actions/call-evm-contract.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowBlockchain/actions/call-evm-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params[]": [
      {}
    ]
  }
}'
```

## Actions (40)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Flow Blockchain. |

### Account Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Key](actions/get-account-key.md) | read | Retrieves an account key from Flow Blockchain. |

### Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blocks by Height](actions/get-blocks-by-height.md) | read | Retrieves blocks from Flow Blockchain by height. |
| [Get Blocks by ID](actions/get-blocks-by-id.md) | read | Retrieves blocks from Flow Blockchain by ID. |

### Block Payload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Payload](actions/get-block-payload.md) | read | Retrieves a block payload from Flow Blockchain. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from Flow Blockchain. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Events](actions/get-events.md) | read | Retrieves events from Flow Blockchain. |

### Evm Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Balance](actions/get-evm-balance.md) | read | Retrieves an EVM balance from Flow Blockchain. |
| [Get EVM Transaction Count](actions/get-evm-transaction-count.md) | read | Retrieves an EVM transaction count from Flow Blockchain. |

### Evm Block

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Block by Hash](actions/get-evm-block-by-hash.md) | read | Retrieves an EVM block from Flow Blockchain by hash. |
| [Get EVM Block by Number](actions/get-evm-block-by-number.md) | read | Retrieves an EVM block from Flow Blockchain by number. |
| [Get EVM Block Number](actions/get-evm-block-number.md) | read | Retrieves the latest EVM block number from Flow Blockchain. |
| [Get EVM Block Transaction Count by Hash](actions/get-evm-block-transaction-count-by-hash.md) | read | Retrieves EVM block transaction count from Flow Blockchain by hash. |
| [Get EVM Block Transaction Count by Number](actions/get-evm-block-transaction-count-by-number.md) | read | Retrieves EVM block transaction count from Flow Blockchain by number. |

### Evm Call

| Action | Operation | Description |
| --- | --- | --- |
| [Call EVM Contract](actions/call-evm-contract.md) | read | Retrieves EVM contract call results from Flow Blockchain. |

### Evm Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Contract Code](actions/get-evm-contract-code.md) | read | Retrieves EVM contract code from Flow Blockchain. |

### Evm Fee

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Fee History](actions/get-evm-fee-history.md) | read | Retrieves EVM fee history from Flow Blockchain. |
| [Get EVM Gas Price](actions/get-evm-gas-price.md) | read | Retrieves the EVM gas price from Flow Blockchain. |
| [Get EVM Priority Fee](actions/get-evm-priority-fee.md) | read | Retrieves the EVM priority fee from Flow Blockchain. |

### Evm Gas Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate EVM Gas](actions/estimate-evm-gas.md) | read | Retrieves an EVM gas estimate from Flow Blockchain. |

### Evm Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Logs](actions/get-evm-logs.md) | read | Retrieves EVM logs from Flow Blockchain. |

### Evm Network

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Chain ID](actions/get-evm-chain-id.md) | read | Retrieves the EVM chain ID from Flow Blockchain. |
| [Get EVM Network ID](actions/get-evm-network-id.md) | read | Retrieves the EVM network ID from Flow Blockchain. |

### Evm Node

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Client Version](actions/get-evm-client-version.md) | read | Retrieves the EVM client version from Flow Blockchain. |
| [Get EVM Sync Status](actions/get-evm-sync-status.md) | read | Retrieves EVM sync status from Flow Blockchain. |

### Evm Storage

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Storage Slot](actions/get-evm-storage-slot.md) | read | Retrieves an EVM storage slot from Flow Blockchain. |

### Evm Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Transaction by Block Hash and Index](actions/get-evm-transaction-by-block-hash-and-index.md) | read | Retrieves an EVM transaction from Flow Blockchain by block hash and index. |
| [Get EVM Transaction by Block Number and Index](actions/get-evm-transaction-by-block-number-and-index.md) | read | Retrieves an EVM transaction from Flow Blockchain by block number and index. |
| [Get EVM Transaction by Hash](actions/get-evm-transaction-by-hash.md) | read | Retrieves an EVM transaction from Flow Blockchain by hash. |
| [Send EVM Raw Transaction](actions/send-evm-raw-transaction.md) | create | Submits a raw EVM transaction to Flow Blockchain. |

### Evm Transaction Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Get EVM Block Receipts](actions/get-evm-block-receipts.md) | read | Retrieves EVM block receipts from Flow Blockchain. |
| [Get EVM Transaction Receipt](actions/get-evm-transaction-receipt.md) | read | Retrieves an EVM transaction receipt from Flow Blockchain. |

### Execution Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Execution Result](actions/get-execution-result.md) | read | Retrieves an execution result from Flow Blockchain. |
| [Get Execution Results by Block](actions/get-execution-results-by-block.md) | read | Retrieves execution results from Flow Blockchain by block. |

### Network

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network Parameters](actions/get-network-parameters.md) | read | Retrieves network parameters from Flow Blockchain. |

### Node Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Node Version Info](actions/get-node-version-info.md) | read | Retrieves node version information from Flow Blockchain. |

### Script Result

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Cadence Script](actions/execute-cadence-script.md) | read | Executes a Cadence script on Flow Blockchain. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Flow Blockchain. |
| [Submit Signed Transaction](actions/submit-signed-transaction.md) | create | Submits a signed transaction to Flow Blockchain. |

### Transaction Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction Result](actions/get-transaction-result.md) | read | Retrieves a transaction result from Flow Blockchain. |

