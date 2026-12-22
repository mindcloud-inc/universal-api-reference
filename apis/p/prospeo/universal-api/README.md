# <img src="https://images.mindcloud.co/apps/icons/prospeo_1778083812290.png" alt="Prospeo logo" width="28" height="28"> Prospeo: Universal API

Find, enrich, and sync B2B leads and company data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/prospeo/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://prospeo.io
- **Vendor API docs:** https://prospeo.io/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Bulk Enrich Companies](actions/bulk-enrich-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/bulk-enrich-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data[]": [
      {
        "identifier": "microsoft",
        "company_website": "microsoft.com"
      }
    ]
  }
}'
```

## Actions (23)

### Account Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves account information from Prospeo. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Enrich Companies](actions/bulk-enrich-companies.md) | read | Retrieves enriched company data from Prospeo in bulk. |
| [Enrich Company](actions/enrich-company.md) | read | Retrieves enriched company data from Prospeo. |
| [Enrich Company by Search Result ID](actions/enrich-company-by-search-result-id.md) | read | Retrieves enriched company data from Prospeo by search result ID. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Prospeo. |
| [Search Companies by Company List](actions/search-companies-by-company-list.md) | read | Finds companies in Prospeo by company list. |
| [Search Companies by Funding and Growth](actions/search-companies-by-funding-and-growth.md) | read | Finds companies in Prospeo by funding and growth. |
| [Search Companies by Industry and Headcount](actions/search-companies-by-industry-and-headcount.md) | read | Finds companies in Prospeo by industry and headcount. |
| [Search Companies by Technology](actions/search-companies-by-technology.md) | read | Finds companies in Prospeo by technology. |

### Job Title Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Title Suggestions](actions/get-job-title-suggestions.md) | read | Finds job title suggestions in Prospeo. |

### Location Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location Suggestions](actions/get-location-suggestions.md) | read | Finds location suggestions in Prospeo. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Enrich Persons](actions/bulk-enrich-persons.md) | read | Retrieves enriched person data from Prospeo in bulk. |
| [Bulk Enrich Persons with Mobile](actions/bulk-enrich-persons-with-mobile.md) | read | Retrieves enriched person data from Prospeo in bulk with mobile numbers. |
| [Enrich Person](actions/enrich-person.md) | read | Retrieves enriched person data from Prospeo. |
| [Enrich Person by Search Result ID](actions/enrich-person-by-search-result-id.md) | read | Retrieves enriched person data from Prospeo by search result ID. |
| [Enrich Person with Mobile](actions/enrich-person-with-mobile.md) | read | Retrieves enriched person data from Prospeo with mobile numbers. |
| [Enrich Person with Verified Email Only](actions/enrich-person-with-verified-email-only.md) | read | Retrieves enriched person data from Prospeo with verified email only. |
| [Search Persons](actions/search-persons.md) | read | Finds persons in Prospeo. |
| [Search Persons by Company List](actions/search-persons-by-company-list.md) | read | Finds persons in Prospeo by company list. |
| [Search Persons by Department](actions/search-persons-by-department.md) | read | Finds persons in Prospeo by department. |
| [Search Persons by Location](actions/search-persons-by-location.md) | read | Finds persons in Prospeo by location. |
| [Search Persons by Title and Seniority](actions/search-persons-by-title-and-seniority.md) | read | Finds persons in Prospeo by title and seniority. |
| [Search Persons with Verified Contact Details](actions/search-persons-with-verified-contact-details.md) | read | Finds persons in Prospeo with verified contact details. |

