# <img src="https://images.mindcloud.co/apps/icons/handelsregister-ai_1776088735876.png" alt="Handelsregister AI logo" width="28" height="28"> Handelsregister AI: Universal API

Search German commercial-register organizations, fetch company details, and retrieve official registry documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/handelsregisterAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://handelsregister.ai/
- **Vendor API docs:** https://handelsregister.ai/en/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Organizations](actions/search-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/search-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "BMW AG"
  }
}'
```

## Actions (9)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Token](actions/create-api-token.md) | create | Creates a new API token in Handelsregister AI. |
| [List API Tokens](actions/list-api-tokens.md) | read | Retrieves a list of API tokens from Handelsregister AI. |
| [Revoke API Token](actions/revoke-api-token.md) | delete | Revokes an existing API token from Handelsregister AI. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Balance Sheet Accounts](actions/get-company-balance-sheet-accounts.md) | read | Retrieves company balance sheet accounts from Handelsregister AI. |
| [Get Company Financial KPIs](actions/get-company-financial-kpis.md) | read | Retrieves company financial KPIs from Handelsregister AI. |
| [Get Company Profile](actions/get-company-profile.md) | read | Retrieves a company profile from Handelsregister AI. |
| [Get Company With AI Search](actions/get-company-with-ai-search.md) | read | Retrieves a company using AI search in Handelsregister AI. |
| [Search Organizations](actions/search-organizations.md) | read | Finds organizations in Handelsregister AI by search query. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Download Shareholders List Document](actions/download-shareholders-list-document.md) | read | Retrieves a shareholders list document from Handelsregister AI. |

