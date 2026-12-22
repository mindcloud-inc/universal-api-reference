# <img src="https://images.mindcloud.co/apps/icons/zillow-econ_1776963354872.png" alt="Zillow Econ logo" width="28" height="28"> Zillow Econ: Universal API

Bridge-hosted Zillow economic data access. Requires a Bridge account and approved Zillow Econ datasets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zillowEcon/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bridgedataoutput.com/docs/explorer/zillow-group-econ-data
- **Vendor API docs:** https://bridgedataoutput.com/docs/platform

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get region metadata](actions/get-region-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zillowEcon/actions/get-region-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stateCodeFIPS": "48"
  }
}'
```

## Actions (3)

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get region metadata](actions/get-region-metadata.md) | read | Retrieves region metadata from Zillow Econ. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get market type metadata](actions/get-market-type-metadata.md) | read | Retrieves market type metadata from Zillow Econ. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get market report](actions/get-market-report.md) | read | Retrieves market report data from Zillow Econ. |

