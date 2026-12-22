# <img src="https://images.mindcloud.co/apps/icons/images-23_1774873316931.png" alt="Kylas CRM logo" width="28" height="28"> Kylas CRM: Universal API

Manage contacts, tasks, meetings, users, notes, pipelines, and CRM configuration in Kylas.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kylasCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kylas.io
- **Vendor API docs:** https://www.postman.com/kylasqa/kylas-apis/documentation/awdync1/kylas-apis-public

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Lead Duplicates](actions/check-lead-duplicates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/check-lead-duplicates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Kylas CRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Kylas CRM by ID. |
| [Get Contact Layout](actions/get-contact-layout.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Lookup Contacts](actions/lookup-contacts.md) | read |  |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Kylas CRM by search filters. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Kylas CRM. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Deals](actions/lookup-deals.md) | read |  |
| [Search Deals](actions/search-deals.md) | read | Finds deals in Kylas CRM by search filters. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Check Lead Duplicates](actions/check-lead-duplicates.md) | read |  |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Kylas CRM. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from Kylas CRM. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Kylas CRM by ID. |
| [Get Lead Layout](actions/get-lead-layout.md) | read | Retrieves lead form fields from Kylas CRM. |
| [Lookup Leads](actions/lookup-leads.md) | read |  |
| [Search Leads](actions/search-leads.md) | read | Finds leads in Kylas CRM by search filters. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Kylas CRM. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Create Layout](actions/get-task-create-layout.md) | read | Retrieves task form fields from Kylas CRM. |
| [List Tasks](actions/list-tasks.md) | read |  |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |
| [Lookup Teams](actions/lookup-teams.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Currencies](actions/add-currencies.md) | create |  |
| [List Active Currencies](actions/list-active-currencies.md) | read |  |
| [List Fields](actions/list-fields.md) | read |  |
| [Lookup Deal Pipelines](actions/lookup-deal-pipelines.md) | read |  |
| [Lookup Lead Pipelines](actions/lookup-lead-pipelines.md) | read |  |
| [Search Pipelines](actions/search-pipelines.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Kylas CRM by ID. |
| [List Users](actions/list-users.md) | read |  |
| [Lookup Users](actions/lookup-users.md) | read |  |
| [Search Users](actions/search-users.md) | read |  |

