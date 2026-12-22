# <img src="https://images.mindcloud.co/apps/icons/hubflo_1773863116155.png" alt="Hubflo logo" width="28" height="28"> Hubflo: Universal API

Client portal and deal workflow platform for firms managing proposals, projects, tasks, and client collaboration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hubflo/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hubflo.com
- **Vendor API docs:** https://hubflo.readme.io/reference/the-hubflo-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Create Ping](actions/create-ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubflo/actions/create-ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Hubflo. |
| [List Companies](actions/list-companies.md) | read | Retrieves all company records from Hubflo. |
| [Retrieve Company](actions/retrieve-company.md) | read | Retrieves a company from Hubflo by ID. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Hubflo. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Hubflo. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all contact records from Hubflo. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from Hubflo by ID. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Hubflo. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves all available organizations from Hubflo. |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ping](actions/create-ping.md) | read | Checks Hubflo API authentication with a ping. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Hubflo. |
| [List Projects](actions/list-projects.md) | read | Retrieves all project records from Hubflo. |
| [Retrieve Project](actions/retrieve-project.md) | read | Retrieves a project from Hubflo by ID. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Hubflo. |

### Proposal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Proposal](actions/create-proposal.md) | create | Creates a draft proposal in Hubflo. |
| [Create Quote Item for Proposal](actions/create-quote-item-for-proposal.md) | create | Creates a quote item for a Hubflo proposal. |
| [Issue Proposal](actions/issue-proposal.md) | create | Issues a draft proposal in Hubflo. |
| [List Proposals](actions/list-proposals.md) | read | Retrieves all proposal records from Hubflo. |
| [Retrieve Proposal](actions/retrieve-proposal.md) | read | Retrieves a proposal from Hubflo by ID. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Hubflo. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all task records from Hubflo. |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a task from Hubflo by ID. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Hubflo. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Hubflo. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves all workspace records from Hubflo. |
| [Retrieve Workspace](actions/retrieve-workspace.md) | read | Retrieves a workspace from Hubflo by ID. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in Hubflo. |

