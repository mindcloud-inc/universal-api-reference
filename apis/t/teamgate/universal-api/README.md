# <img src="https://images.mindcloud.co/apps/icons/teamgate_1774640194387.png" alt="Teamgate logo" width="28" height="28"> Teamgate: Universal API

Manage leads, people, companies, deals, and activities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teamgate/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.teamgate.com
- **Vendor API docs:** https://developers.teamgate.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Teamgate. |
| [Update Activity](actions/update-activity.md) | update | Updates an activity in Teamgate. |

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Teamgate. |

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in Teamgate. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create | Creates a new call in Teamgate. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Teamgate. |
| [Delete Company](actions/delete-company.md) | delete | Deletes a company from Teamgate. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Teamgate. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Teamgate. |
| [List Deal Companies](actions/list-deal-companies.md) | read | Retrieves companies for a deal in Teamgate. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in Teamgate. |
| [Update Company](actions/update-company.md) | update | Updates a company in Teamgate. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Teamgate. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes a deal from Teamgate. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from Teamgate. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from Teamgate. |
| [List Person Deals](actions/list-person-deals.md) | read | Retrieves deals for a person in Teamgate. |
| [Search Deals](actions/search-deals.md) | read | Finds deals in Teamgate. |
| [Update Deal](actions/update-deal.md) | update | Updates a deal in Teamgate. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Teamgate. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes a lead from Teamgate. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Teamgate. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Teamgate. |
| [Search Leads](actions/search-leads.md) | read | Finds leads in Teamgate. |
| [Update Lead](actions/update-lead.md) | update | Updates a lead in Teamgate. |

### Lead Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Activities](actions/list-lead-activities.md) | read | Retrieves activities for a lead in Teamgate. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Teamgate. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Teamgate. |
| [Delete Person](actions/delete-person.md) | delete | Deletes a person from Teamgate. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Teamgate. |
| [List Deal People](actions/list-deal-people.md) | read | Retrieves people for a deal in Teamgate. |
| [List People](actions/list-people.md) | read | Retrieves people from Teamgate. |
| [Search People](actions/search-people.md) | read | Finds people in Teamgate. |
| [Update Person](actions/update-person.md) | update | Updates a person in Teamgate. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Statuses](actions/list-lead-statuses.md) | read | Retrieves lead statuses from Teamgate. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Teamgate. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Teamgate. |
| [List Pipelines](actions/list-pipelines.md) | read | Retrieves pipelines from Teamgate. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from Teamgate. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Teamgate. |

