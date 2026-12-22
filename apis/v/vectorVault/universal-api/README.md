# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-10-as-09_1775823767806.png" alt="Vector Vault logo" width="28" height="28"> Vector Vault: Universal API

Search, chat, and manage AI knowledge vaults

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vectorVault/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vectorvault.io
- **Vendor API docs:** https://github.com/John-Rood/VectorVault/tree/main/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Vaults](actions/list-vaults.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vectorVault/actions/list-vaults/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Vaults](actions/list-vaults.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | create |  |

