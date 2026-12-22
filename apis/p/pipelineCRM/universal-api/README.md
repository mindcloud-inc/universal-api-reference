# <img src="https://images.mindcloud.co/apps/icons/pipeline-crm_1773855615985.png" alt="Pipeline CRM logo" width="28" height="28"> Pipeline CRM: Universal API

Manage Pipeline CRM deals, people, companies, tasks, and activities

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pipelineCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.pipelinecrm.com
- **Vendor API docs:** https://app.pipelinecrm.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Activities](actions/list-activities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipelineCRM/actions/list-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity note in Pipeline CRM. |
| [List Activities](actions/list-activities.md) | read | Finds activity notes in Pipeline CRM for a deal, person, or company. |
| [Retrieve Activity](actions/retrieve-activity.md) | read | Retrieves an activity note from Pipeline CRM. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity note in Pipeline CRM. |

### Calendar Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar Entry](actions/create-calendar-entry.md) | create | Creates a new calendar task or event in Pipeline CRM. |
| [Delete Calendar Entry](actions/delete-calendar-entry.md) | delete | Deletes an existing calendar entry from Pipeline CRM. |
| [List Calendar Entries](actions/list-calendar-entries.md) | read | Finds calendar entries in Pipeline CRM. |
| [Retrieve Calendar Entry](actions/retrieve-calendar-entry.md) | read | Retrieves a calendar entry from Pipeline CRM. |
| [Update Calendar Entry](actions/update-calendar-entry.md) | update | Updates an existing calendar entry in Pipeline CRM. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Pipeline CRM. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from Pipeline CRM. |
| [List Companies](actions/list-companies.md) | read | Finds companies in Pipeline CRM. |
| [Retrieve Company](actions/retrieve-company.md) | read | Retrieves a company from Pipeline CRM. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Pipeline CRM. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in Pipeline CRM. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Pipeline CRM. |
| [List Deals](actions/list-deals.md) | read | Finds deals in Pipeline CRM. |
| [Retrieve Deal](actions/retrieve-deal.md) | read | Retrieves a deal from Pipeline CRM. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Pipeline CRM. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Pipeline CRM. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from Pipeline CRM. |
| [List People](actions/list-people.md) | read | Finds people in Pipeline CRM. |
| [Retrieve Person](actions/retrieve-person.md) | read | Retrieves a person from Pipeline CRM. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Pipeline CRM. |

