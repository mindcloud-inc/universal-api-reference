# <img src="https://images.mindcloud.co/apps/icons/moskit_1773939830404.png" alt="Moskit logo" width="28" height="28"> Moskit: Universal API

Manage contacts, companies, deals, projects, and sales activities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moskit/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.moskitcrm.com
- **Vendor API docs:** https://moskit.stoplight.io/docs/api-v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moskit/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (26)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Moskit. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Moskit. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Moskit. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Moskit by search criteria. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Moskit. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Moskit. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Moskit. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Moskit. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Moskit by search criteria. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Moskit. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Moskit. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from Moskit. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from Moskit. |
| [Search Deals](actions/search-deals.md) | read | Finds deals in Moskit by search criteria. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Moskit. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Moskit. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Moskit. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Moskit. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in Moskit by search criteria. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Moskit. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in Moskit. |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Moskit. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Moskit. |
| [Search Activities](actions/search-activities.md) | read | Finds activities in Moskit by search criteria. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in Moskit. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Moskit. |

