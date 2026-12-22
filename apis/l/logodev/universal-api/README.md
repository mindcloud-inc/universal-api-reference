# <img src="https://images.mindcloud.co/apps/icons/opengraph_1776193462769.png" alt="Logo.dev logo" width="28" height="28"> Logo.dev: Universal API

Find company logos and brand data by domain, name, or ticker

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/logodev/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.logo.dev
- **Vendor API docs:** https://www.logo.dev/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Company Domains](actions/search-company-domains.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logodev/actions/search-company-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

## Actions (3)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Logo by Domain](actions/get-company-logo-by-domain.md) | read | Retrieves a company logo from Logo.dev by domain. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Describe Company](actions/describe-company.md) | read | Retrieves company details from Logo.dev by domain. |
| [Search Company Domains](actions/search-company-domains.md) | read | Finds company domains in Logo.dev. |

