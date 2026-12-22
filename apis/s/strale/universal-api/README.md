# <img src="https://images.mindcloud.co/apps/icons/strale_1777041800495.png" alt="Strale logo" width="28" height="28"> Strale: Universal API

Run Strale capabilities, search solutions, and verify transactions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/strale/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://strale.dev
- **Vendor API docs:** https://strale.dev/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Wallet Balance](actions/get-wallet-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strale/actions/get-wallet-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Audit Token

| Action | Operation | Description |
| --- | --- | --- |
| [Reissue Audit Token](actions/reissue-audit-token.md) | create | Reissues an audit token for a transaction in Strale. |

### Capability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capability](actions/get-capability.md) | read | Retrieves a capability from Strale. |
| [List Capabilities](actions/list-capabilities.md) | read | Retrieves capabilities from Strale. |

### Execution

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Capability](actions/execute-capability.md) | create | Executes a capability in Strale. |
| [Execute Task](actions/execute-task.md) | create | Executes a task in Strale using semantic matching. |

### Quality Score

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capability Quality](actions/get-capability-quality.md) | read | Retrieves a capability quality score from Strale. |

### Solution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Solution](actions/get-solution.md) | read | Retrieves a solution from Strale. |
| [List Solutions](actions/list-solutions.md) | read | Retrieves solutions from Strale. |

### Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest Capability](actions/suggest-capability.md) | read | Suggests capabilities or solutions in Strale for a query. |
| [Typeahead Search](actions/typeahead-search.md) | read | Finds capabilities or solutions in Strale by keyword. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transaction](actions/get-transaction.md) | read | Retrieves a transaction from Strale. |
| [List Transactions](actions/list-transactions.md) | read | Retrieves transactions from Strale. |

### Transaction Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Transaction Integrity](actions/verify-transaction-integrity.md) | read | Verifies a transaction integrity trail in Strale. |

### Wallet Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Wallet Balance](actions/get-wallet-balance.md) | read | Retrieves your wallet balance from Strale. |

### Wallet Top-up

| Action | Operation | Description |
| --- | --- | --- |
| [Create Wallet Top-Up](actions/create-wallet-top-up.md) | create | Creates a wallet top-up checkout session in Strale. |

### Wallet Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Wallet Transactions](actions/list-wallet-transactions.md) | read | Retrieves wallet transactions from Strale. |

