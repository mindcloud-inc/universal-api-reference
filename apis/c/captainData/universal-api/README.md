# <img src="https://images.mindcloud.co/apps/icons/captain-data-icon_1775848244316.png" alt="Captain Data logo" width="28" height="28"> Captain Data: Universal API

Captain Data API integration for workspace quotas, people enrichment and search, company enrichment and search, and related Captain Data automation endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/captainData/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.captaindata.com
- **Vendor API docs:** https://docs.captaindata.com/v1/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Quotas](actions/get-quotas.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captainData/actions/get-quotas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich Company](actions/enrich-company.md) | read | Retrieves detailed company data from Captain Data by LinkedIn URL. |
| [Find Company](actions/find-company.md) | read | Finds a company in Captain Data by company name. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Captain Data by Sales Navigator query. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Enrich People](actions/enrich-people.md) | read | Retrieves detailed person data from Captain Data by LinkedIn URL. |
| [Find People](actions/find-people.md) | read | Finds a person in Captain Data by full name. |
| [Search People](actions/search-people.md) | read | Finds people in Captain Data by Sales Navigator query. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Find Company Employees](actions/find-company-employees.md) | read | Finds company employees in Captain Data by company UID. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quotas](actions/get-quotas.md) | read | Retrieves workspace quota details from Captain Data. |

