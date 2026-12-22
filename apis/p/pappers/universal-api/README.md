# <img src="https://images.mindcloud.co/apps/icons/pappers_1774542319324.png" alt="Pappers logo" width="28" height="28"> Pappers: Universal API

Search companies, enrich records, and retrieve legal documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pappers/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pappers.fr
- **Vendor API docs:** https://www.pappers.fr/api/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Usage](actions/get-api-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pappers/actions/get-api-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Api Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Usage](actions/get-api-usage.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |
| [Get Company Accounts](actions/get-company-accounts.md) | read |  |
| [Get Company Map](actions/get-company-map.md) | read |  |
| [Get Company Suggestions](actions/get-company-suggestions.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Search Companies](actions/search-companies.md) | read |  |

### Director

| Action | Operation | Description |
| --- | --- | --- |
| [Search Directors](actions/search-directors.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get INPI Extract](actions/get-inpi-extract.md) | read |  |
| [Get INSEE Status Document](actions/get-insee-status-document.md) | read |  |
| [Get Latest Statutes](actions/get-latest-statutes.md) | read |  |
| [Get Pappers Extract](actions/get-pappers-extract.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Beneficial Ownership Declaration](actions/get-beneficial-ownership-declaration.md) | read |  |
| [Get Financial Report](actions/get-financial-report.md) | read |  |
| [Get Non-Financial Report](actions/get-non-financial-report.md) | read |  |
| [Search Documents](actions/search-documents.md) | read |  |

### Publication

| Action | Operation | Description |
| --- | --- | --- |
| [Search Publications](actions/search-publications.md) | read |  |

