# <img src="https://images.mindcloud.co/apps/icons/k-yve_1776793815346.png" alt="KYVE logo" width="28" height="28"> KYVE: Universal API

KYVE provides public access to validated blockchain data, including KYVE chain state and protocol data through official LCD REST endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kYVE/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kyve.network
- **Vendor API docs:** https://docs.kyve.network/build/web3-devs/endpoints

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Pools Parameters](actions/get-pools-parameters.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-pools-parameters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Assets](actions/get-account-assets.md) | read |  |
| [List Account Funded Pools](actions/list-account-funded-pools.md) | read |  |

### Bundles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bundle Parameters](actions/get-bundle-parameters.md) | read |  |
| [Get Finalized Bundle](actions/get-finalized-bundle.md) | read |  |
| [List Finalized Bundles](actions/list-finalized-bundles.md) | read |  |

### Chain

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Block](actions/get-latest-block.md) | read |  |

### Funders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Funder](actions/get-funder.md) | read |  |
| [List Funders](actions/list-funders.md) | read |  |
| [List Fundings By Funder](actions/list-fundings-by-funder.md) | read |  |
| [List Fundings By Pool](actions/list-fundings-by-pool.md) | read |  |

### Global

| Action | Operation | Description |
| --- | --- | --- |
| [Get Global Parameters](actions/get-global-parameters.md) | read |  |

### Liquid Staking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Last Tokenize Share Record ID](actions/get-last-tokenize-share-record-id.md) | read |  |
| [Get Liquid Parameters](actions/get-liquid-parameters.md) | read |  |
| [Get Liquid Validator](actions/get-liquid-validator.md) | read |  |
| [Get Tokenize Share Lock Info](actions/get-tokenize-share-lock-info.md) | read |  |
| [Get Tokenize Share Record By Denom](actions/get-tokenize-share-record-by-denom.md) | read |  |
| [Get Tokenize Share Record By ID](actions/get-tokenize-share-record-by-id.md) | read |  |
| [Get Tokenize Share Record Rewards](actions/get-tokenize-share-record-rewards.md) | read |  |
| [Get Total Liquid Staked](actions/get-total-liquid-staked.md) | read |  |
| [Get Total Tokenized Staked Assets](actions/get-total-tokenized-staked-assets.md) | read |  |
| [List Liquid Validators](actions/list-liquid-validators.md) | read |  |
| [List Tokenize Share Records](actions/list-tokenize-share-records.md) | read |  |
| [List Tokenize Share Records Owned](actions/list-tokenize-share-records-owned.md) | read |  |

### Pools

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pool](actions/get-pool.md) | read |  |
| [Get Pools Parameters](actions/get-pools-parameters.md) | read |  |
| [List Pools](actions/list-pools.md) | read |  |

### Stakers

| Action | Operation | Description |
| --- | --- | --- |
| [Count Stakers By Pool](actions/count-stakers-by-pool.md) | read |  |
| [Get Staker](actions/get-staker.md) | read |  |
| [Get Stakers Parameters](actions/get-stakers-parameters.md) | read |  |
| [List Stakers](actions/list-stakers.md) | read |  |
| [List Stakers By Pool](actions/list-stakers-by-pool.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Info](actions/get-team-info.md) | read |  |
| [Get Team Vesting Account](actions/get-team-vesting-account.md) | read |  |
| [Get Team Vesting Status](actions/get-team-vesting-status.md) | read |  |
| [Get Team Vesting Status By Time](actions/get-team-vesting-status-by-time.md) | read |  |
| [List Team Vesting Accounts](actions/list-team-vesting-accounts.md) | read |  |

### Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Check Can Validate](actions/check-can-validate.md) | read |  |

### Voting

| Action | Operation | Description |
| --- | --- | --- |
| [Check Can Propose](actions/check-can-propose.md) | read |  |
| [Check Can Vote](actions/check-can-vote.md) | read |  |
| [Get Current Vote Status](actions/get-current-vote-status.md) | read |  |

