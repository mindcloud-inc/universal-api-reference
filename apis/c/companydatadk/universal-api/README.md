# <img src="https://images.mindcloud.co/apps/icons/companydatadk_1776081004402.png" alt="companydata.dk logo" width="28" height="28"> companydata.dk: Universal API

Search Danish companies, financials, and reference data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/companydatadk/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://companydata.dk
- **Vendor API docs:** https://api.companydata.dk/v1/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companydatadk/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves API key account details from companydata.dk. |

