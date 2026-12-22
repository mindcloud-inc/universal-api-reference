# <img src="https://images.mindcloud.co/apps/icons/id-c-f-sr4f8-logos_1777316675851.png" alt="OpenRegister logo" width="28" height="28"> OpenRegister: Universal API

Search and enrich German company register data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openRegister/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openregister.de
- **Vendor API docs:** https://docs.openregister.de

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Advanced Company Search](actions/advanced-company-search.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/advanced-company-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (16)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Advanced Company Search](actions/advanced-company-search.md) | read | Finds companies in OpenRegister using advanced filters. |
| [Autocomplete Companies](actions/autocomplete-companies.md) | read | Finds company matches in OpenRegister as you type. |
| [Get Company](actions/get-company.md) | read | Retrieves company information from OpenRegister by company ID. |
| [Get Company Historical Owners](actions/get-company-historical-owners.md) | read | Retrieves a company's historical owners from OpenRegister. |
| [Get Company Holdings](actions/get-company-holdings.md) | read | Retrieves a company's holdings from OpenRegister. |
| [Get Company Owners](actions/get-company-owners.md) | read | Retrieves a company's owners from OpenRegister. |
| [Get Company UBOs](actions/get-company-ubos.md) | read | Retrieves a company's ultimate beneficial owners from OpenRegister. |
| [Get Person Holdings](actions/get-person-holdings.md) | read | Retrieves a person's holdings from OpenRegister. |
| [Search Company By Website URL](actions/search-company-by-website-url.md) | read | Finds a company in OpenRegister by website URL. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Search Companies](actions/search-companies.md) | read | Finds companies in OpenRegister by name or register details. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Contact Information](actions/get-company-contact-information.md) | read | Retrieves a company's contact information from OpenRegister. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Realtime Document](actions/get-realtime-document.md) | read | Retrieves a realtime company document from OpenRegister. |
| [Get Stored Document](actions/get-stored-document.md) | read | Retrieves a stored document from OpenRegister by document ID. |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [List Monitors](actions/list-monitors.md) | read | Retrieves existing monitor records from OpenRegister. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves person information from OpenRegister by person ID. |
| [Search Persons](actions/search-persons.md) | read | Finds people in OpenRegister using advanced filters. |

