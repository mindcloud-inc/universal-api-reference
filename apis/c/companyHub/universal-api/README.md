# <img src="https://images.mindcloud.co/apps/icons/company-hub_1774641140034.png" alt="CompanyHub logo" width="28" height="28"> CompanyHub: Universal API

Manage contacts, companies, deals, and custom CRM records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/companyHub/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://companyhub.com
- **Vendor API docs:** https://companyhub.com/docs/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyHub/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in a CompanyHub table. |
| [Delete Records](actions/delete-records.md) | delete | Deletes one or more records from a CompanyHub table. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a specific CompanyHub table. |
| [List Records](actions/list-records.md) | read | Retrieves records from a specific CompanyHub table. |
| [Search Records](actions/search-records.md) | read | Finds records in CompanyHub by broad text search. |
| [Search Records by Exact Match](actions/search-records-by-exact-match.md) | read | Finds records in CompanyHub by exact field criteria. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in a CompanyHub table. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from CompanyHub. |

