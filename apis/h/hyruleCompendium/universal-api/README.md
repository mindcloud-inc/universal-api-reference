# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423907219.png" alt="Hyrule Compendium logo" width="28" height="28"> Hyrule Compendium: Universal API

Hyrule Compendium through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hyruleCompendium/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Entry](actions/get-entry.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyruleCompendium/actions/get-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entry": "string"
  }
}'
```

## Actions (3)

### Compendium Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entry](actions/get-entry.md) | read |  |
| [List All Entries](actions/list-all-entries.md) | read |  |
| [List Entries by Category](actions/list-entries-by-category.md) | read |  |

