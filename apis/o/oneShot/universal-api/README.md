# <img src="https://images.mindcloud.co/apps/icons/1shot-icon_1775757601607.png" alt="1Shot logo" width="28" height="28"> 1Shot: Universal API

1Shot is a full-stack web3 infrastructure platform for onchain agents, workflows, and products, with server wallets, contract methods, delegations, x402, and webhooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneShot/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://1shotapi.com
- **Vendor API docs:** https://docs.1shotapi.com/api/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Chains](actions/list-chains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-chains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Chain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Chain Fees](actions/get-chain-fees.md) | read | Retrieves chain fee details from 1Shot API. |
| [List Chains](actions/list-chains.md) | read | Retrieves supported blockchain networks from 1Shot API. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Inspect Contract](actions/inspect-contract.md) | read | Retrieves contract details from 1Shot API. |

### Contract Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Event](actions/create-contract-event.md) | create | Creates a new contract event in 1Shot API. |
| [Get Contract Event](actions/get-contract-event.md) | read | Retrieves contract event details from 1Shot API. |
| [List Contract Events](actions/list-contract-events.md) | read | Retrieves contract events from 1Shot API. |

### Contract Event Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Contract Event Logs](actions/search-contract-event-logs.md) | read | Finds contract event logs in 1Shot API. |

### Contract Method

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contract Method](actions/create-contract-method.md) | create | Creates a new contract method endpoint in 1Shot API. |
| [Get Contract Method](actions/get-contract-method.md) | read | Retrieves contract method endpoint details from 1Shot API. |
| [List Contract Methods](actions/list-contract-methods.md) | read | Retrieves contract method endpoints from 1Shot API. |

### Contract Method Encode Result

| Action | Operation | Description |
| --- | --- | --- |
| [Encode Contract Method](actions/encode-contract-method.md) | read | Encodes contract method input data in 1Shot API. |

### Contract Method Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Contract Method](actions/estimate-contract-method.md) | read | Estimates a contract method transaction in 1Shot API. |

### Contract Method Test Result

| Action | Operation | Description |
| --- | --- | --- |
| [Test Contract Method](actions/test-contract-method.md) | read | Tests a contract method endpoint in 1Shot API. |

### Delegation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Delegation](actions/create-delegation.md) | create | Creates a new wallet delegation in 1Shot API. |
| [List Delegations](actions/list-delegations.md) | read | Retrieves delegations for a wallet in 1Shot API. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Contract Method](actions/execute-contract-method.md) | create | Creates a blockchain transaction from a contract method in 1Shot API. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves transaction details from 1Shot API. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transaction records from 1Shot API. |
| [Transfer Native Token](actions/transfer-native-token.md) | create | Creates a native token transfer from a 1Shot API wallet. |

### Wallet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Wallet](actions/create-wallet.md) | create | Creates a new wallet in 1Shot API. |
| [Get Wallet](actions/get-wallet.md) | read | Retrieves wallet details from 1Shot API. |
| [List Wallets](actions/list-wallets.md) | read | Retrieves wallet records from 1Shot API. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read | Retrieves webhook endpoint configurations from 1Shot API. |

### Webhook Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Triggers](actions/list-webhook-triggers.md) | read | Retrieves webhook trigger types from 1Shot API. |

