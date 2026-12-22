# <img src="https://images.mindcloud.co/apps/icons/n-mkr_1776114297982.png" alt="NMKR logo" width="28" height="28"> NMKR: Universal API

Create, mint, and manage NFTs and tokenized assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nMKR/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://studio.nmkr.io
- **Vendor API docs:** https://docs.nmkr.io/nmkr-studio-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nMKR/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves all your projects from NMKR. |

