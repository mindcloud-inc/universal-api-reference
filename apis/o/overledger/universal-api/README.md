# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-overledger-dev-48x48_1777919311459.png" alt="Overledger logo" width="28" height="28"> Overledger: Universal API

Build blockchain workflows with Quant Overledger APIs for supported tokens, smart contracts, transactions, account searches, and webhooks across supported networks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/overledger/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://quant.network/overledger-platform/
- **Vendor API docs:** https://docs.overledger.dev/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Supported Fungible Tokens](actions/list-supported-fungible-tokens.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/overledger/actions/list-supported-fungible-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Account Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Update Account Webhook Callback URL](actions/update-account-webhook-callback-url.md) | update |  |

### Address Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Sequence](actions/get-address-sequence.md) | read |  |

### Fungible Token

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Fungible Tokens](actions/list-supported-fungible-tokens.md) | read |  |

### Smart Contract Read

| Action | Operation | Description |
| --- | --- | --- |
| [Read Smart Contract Function](actions/read-smart-contract-function.md) | read |  |

### Smart Contract Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Smart Contract Webhook](actions/create-smart-contract-webhook.md) | create |  |

### Utxo State

| Action | Operation | Description |
| --- | --- | --- |
| [Get UTXO State](actions/get-utxo-state.md) | read |  |

