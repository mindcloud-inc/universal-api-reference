# <img src="https://images.mindcloud.co/apps/icons/insightly_1773332541177.png" alt="Insightly logo" width="28" height="28"> Insightly: Universal API

Insightly: Manage CRM contacts, leads, organizations, opportunities, projects, and tasks through the official Insightly CRM API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/insightly/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.insightly.com/
- **Vendor API docs:** https://api.insightly.com/v3.1/Help

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightly/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Insightly. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Insightly by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from Insightly. |
| [Search Contacts](actions/search-contacts.md) | read | Finds contacts in Insightly by search filters. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Insightly. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Insightly. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Insightly by ID. |
| [List Leads](actions/list-leads.md) | read | Retrieves a list of leads from Insightly. |
| [Search Leads](actions/search-leads.md) | read | Finds leads in Insightly by search filters. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Insightly. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates a new opportunity in Insightly. |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity from Insightly by ID. |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves a list of opportunities from Insightly. |
| [Search Opportunities](actions/search-opportunities.md) | read | Finds opportunities in Insightly by search filters. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an existing opportunity in Insightly. |

### Organisation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organisation](actions/create-organisation.md) | create | Creates a new organisation in Insightly. |
| [Get Organisation](actions/get-organisation.md) | read | Retrieves an organisation from Insightly by ID. |
| [List Organisations](actions/list-organisations.md) | read | Retrieves a list of organisations from Insightly. |
| [Search Organisations](actions/search-organisations.md) | read | Finds organisations in Insightly by search filters. |
| [Update Organisation](actions/update-organisation.md) | update | Updates an existing organisation in Insightly. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Insightly. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Insightly by ID. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Insightly. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in Insightly by search filters. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Insightly. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Insightly. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Insightly by ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Insightly. |
| [Search Tasks](actions/search-tasks.md) | read | Finds tasks in Insightly by search filters. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Insightly. |

