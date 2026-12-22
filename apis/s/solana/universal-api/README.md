# <img src="https://images.mindcloud.co/apps/icons/solana-logo_1776116156998.png" alt="Solana logo" width="28" height="28"> Solana: Universal API

Solana JSON-RPC API

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/solana/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://solana.com/
- **Vendor API docs:** https://solana.com/docs/rpc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Block Height](actions/get-block-height.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solana/actions/get-block-height/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Height](actions/get-block-height.md) | read | Retrieves the current block height from Solana. |
| [Get Block Production](actions/get-block-production.md) | read | Retrieves block production details from Solana. |
| [Get Block Production (Draft Variant)](actions/get-block-production-draft-variant.md) | read | Retrieves block production details from Solana. |
| [Get Cluster Nodes](actions/get-cluster-nodes.md) | read | Retrieves cluster node details from Solana. |
| [Get Epoch Info](actions/get-epoch-info.md) | read | Retrieves current epoch information from Solana. |
| [Get Epoch Schedule](actions/get-epoch-schedule.md) | read | Retrieves the epoch schedule from Solana. |
| [Get First Available Block](actions/get-first-available-block.md) | read | Retrieves the first available block from Solana. |
| [Get Genesis Hash](actions/get-genesis-hash.md) | read | Retrieves the genesis hash from Solana. |
| [Get Health](actions/get-health.md) | read | Retrieves the node health status from Solana. |
| [Get Highest Snapshot Slot](actions/get-highest-snapshot-slot.md) | read | Retrieves highest snapshot slots from Solana. |
| [Get Identity](actions/get-identity.md) | read | Retrieves the node identity from Solana. |
| [Get Inflation Governor](actions/get-inflation-governor.md) | read | Retrieves inflation governor settings from Solana. |
| [Get Inflation Rate](actions/get-inflation-rate.md) | read | Retrieves the current inflation rate from Solana. |
| [Get Largest Accounts](actions/get-largest-accounts.md) | read | Retrieves the largest accounts from Solana. |
| [Get Latest Blockhash](actions/get-latest-blockhash.md) | read | Retrieves the latest blockhash from Solana. |
| [Get Leader Schedule](actions/get-leader-schedule.md) | read | Retrieves the leader schedule from Solana. |
| [Get Max Retransmit Slot](actions/get-max-retransmit-slot.md) | read | Retrieves the max retransmit slot from Solana. |
| [Get Max Shred Insert Slot](actions/get-max-shred-insert-slot.md) | read | Retrieves the max shred insert slot from Solana. |
| [Get Recent Performance Samples](actions/get-recent-performance-samples.md) | read | Retrieves recent performance samples from Solana. |
| [Get Recent Performance Samples (Draft Variant)](actions/get-recent-performance-samples-draft-variant.md) | read | Retrieves recent performance samples from Solana. |
| [Get Recent Prioritization Fees](actions/get-recent-prioritization-fees.md) | read | Retrieves recent prioritization fees from Solana. |
| [Get Recent Prioritization Fees (Draft Variant)](actions/get-recent-prioritization-fees-draft-variant.md) | read | Retrieves recent prioritization fees from Solana. |
| [Get Slot](actions/get-slot.md) | read | Retrieves the current slot from Solana. |
| [Get Slot Leader](actions/get-slot-leader.md) | read | Retrieves the current slot leader from Solana. |
| [Get Stake Minimum Delegation](actions/get-stake-minimum-delegation.md) | read | Retrieves the minimum stake delegation from Solana. |
| [Get Supply](actions/get-supply.md) | read | Retrieves the current token supply from Solana. |
| [Get Transaction Count](actions/get-transaction-count.md) | read | Retrieves the transaction count from Solana. |
| [Get Version](actions/get-version.md) | read | Retrieves node version details from Solana. |
| [Get Vote Accounts](actions/get-vote-accounts.md) | read | Retrieves vote accounts from Solana. |
| [Minimum Ledger Slot](actions/minimum-ledger-slot.md) | read | Retrieves the minimum ledger slot from Solana. |

