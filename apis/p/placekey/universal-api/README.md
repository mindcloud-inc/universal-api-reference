# <img src="https://images.mindcloud.co/apps/icons/placekey_1776783284918.png" alt="Placekey logo" width="28" height="28"> Placekey: Universal API

Placekey provides APIs for matching physical locations, addresses, and points of interest to stable Placekey identifiers for deduplication, joining, and location intelligence workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/placekey/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.placekey.io/
- **Vendor API docs:** https://docs.placekey.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Placekey](actions/get-placekey.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placekey/actions/get-placekey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Placekey Batch Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Placekeys](actions/get-placekeys.md) | read | Retrieves Placekeys for multiple locations in Placekey. |

### Placekey Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Placekey](actions/get-placekey.md) | read | Retrieves a Placekey for one location in Placekey. |

