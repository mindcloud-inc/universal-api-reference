# <img src="https://images.mindcloud.co/apps/icons/socitcom_1774900936901.png" alt="Société.com logo" width="28" height="28"> Société.com: Universal API

Search and retrieve French company legal, financial, officer, and document data from Société.com.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/socitcom/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.societe.com/
- **Vendor API docs:** https://api.societe.com/apisite/documentations/v1/documentation-api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Client Information](actions/get-client-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socitcom/actions/get-client-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Client Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client Information](actions/get-client-information.md) | read | Retrieves client account information from Société.com. |

### Client Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Client Log](actions/list-client-log.md) | read | Retrieves client API usage logs from Société.com. |

### Company Autocomplete Results

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Companies](actions/autocomplete-companies.md) | read | Finds company autocomplete suggestions in Société.com. |

### Company Collective Procedures

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Collective Procedures](actions/list-company-collective-procedures.md) | read | Retrieves company collective procedures from Société.com. |

### Company Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Contact Details](actions/get-company-contact-details.md) | read | Retrieves company contact details from Société.com. |

### Company Establishments

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Establishments](actions/list-company-establishments.md) | read | Retrieves company establishments from Société.com. |

### Company Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Events](actions/list-company-events.md) | read | Retrieves company events from Société.com. |

### Company Existence

| Action | Operation | Description |
| --- | --- | --- |
| [Check Company Exists](actions/check-company-exists.md) | read | Checks whether a company exists in Société.com. |

### Company Financial Statements

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Financial Statements](actions/list-company-financial-statements.md) | read | Retrieves company financial statements from Société.com. |

### Company Legal Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Legal Information](actions/get-company-legal-information.md) | read | Retrieves company legal information from Société.com. |

### Company Officers

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Officers](actions/list-company-officers.md) | read | Retrieves company officers from Société.com. |

### Company Official Documents

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Official Documents](actions/list-company-official-documents.md) | read | Retrieves company official documents from Société.com. |

### Company Scoring

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Scoring](actions/get-company-scoring.md) | read | Retrieves company scoring from Société.com. |

### Company Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Société.com by company name. |

### Company Trademarks

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Trademarks](actions/list-company-trademarks.md) | read | Retrieves company trademarks from Société.com. |

### Establishment Autocomplete Results

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Establishments](actions/autocomplete-establishments.md) | read | Finds establishment autocomplete suggestions in Société.com. |

### Establishment Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search Establishments](actions/search-establishments.md) | read | Finds establishments in Société.com by company name. |

### Officer Autocomplete Results

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Officers](actions/autocomplete-officers.md) | read | Finds officer autocomplete suggestions in Société.com. |

### Officer Mandates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Officer Mandates](actions/get-officer-mandates.md) | read | Retrieves officer mandates from Société.com. |

### Official Document Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Official Document](actions/download-official-document.md) | read | Downloads an official document from Société.com. |

