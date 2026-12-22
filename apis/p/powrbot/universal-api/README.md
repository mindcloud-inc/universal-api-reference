# <img src="https://images.mindcloud.co/apps/icons/powrbot_1776089675540.png" alt="Powrbot logo" width="28" height="28"> Powrbot: Universal API

Search and enrich company records with public web data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/powrbot/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://powrbot.com/
- **Vendor API docs:** https://powrbot.com/cpages/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Company](actions/search-company.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/powrbot/actions/search-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company": "string"
  }
}'
```

## Actions (5)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Search Company](actions/search-company.md) | read | Finds a company in Powrbot by company name. |

### Search Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Download Search CSV](actions/download-search-csv.md) | read | Retrieves CSV output for a Powrbot bulk search. |

### Search Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search](actions/get-search.md) | read | Retrieves a bulk search job from Powrbot. |
| [List Searches](actions/list-searches.md) | read | Retrieves bulk search jobs from Powrbot. |
| [Start Bulk Search](actions/start-bulk-search.md) | create | Creates a bulk search job in Powrbot. |

