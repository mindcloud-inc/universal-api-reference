# <img src="https://images.mindcloud.co/apps/icons/central-station-crm_1775166266543.png" alt="CentralStationCRM logo" width="28" height="28"> CentralStationCRM: Universal API

Manage contacts, deals, tasks, and team sales work

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/centralStationCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://centralstationcrm.com
- **Vendor API docs:** https://api.centralstationcrm.net/api-docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Connection](actions/check-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/check-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in CentralStationCRM. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from CentralStationCRM. |
| [Get Company](actions/get-company.md) | read | Retrieves a single company from CentralStationCRM. |
| [List Companies](actions/list-companies.md) | read | Retrieves all available companies from CentralStationCRM. |
| [Merge Companies](actions/merge-companies.md) | update | Merges duplicate company records in CentralStationCRM. |
| [Search Companies](actions/search-companies.md) | read | Finds companies in CentralStationCRM by search term. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in CentralStationCRM. |

### Company Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Companies](actions/count-companies.md) | read | Retrieves the companies count from CentralStationCRM. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Check Connection](actions/check-connection.md) | read | Checks the current CentralStationCRM API connection. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in CentralStationCRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a single deal from CentralStationCRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves all available deals from CentralStationCRM. |
| [Search Deals](actions/search-deals.md) | read | Finds deals in CentralStationCRM by search term. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in CentralStationCRM. |

### Deal Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Deals](actions/count-deals.md) | read | Retrieves the deals count from CentralStationCRM. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in CentralStationCRM. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from CentralStationCRM. |
| [Get Person](actions/get-person.md) | read | Retrieves a single person from CentralStationCRM. |
| [List People](actions/list-people.md) | read | Retrieves all available people from CentralStationCRM. |
| [Merge People](actions/merge-people.md) | update | Merges duplicate people records in CentralStationCRM. |
| [Search People](actions/search-people.md) | read | Finds people in CentralStationCRM by search term. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in CentralStationCRM. |

### Person Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count People](actions/count-people.md) | read | Retrieves the people count from CentralStationCRM. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in CentralStationCRM. |
| [Get Project](actions/get-project.md) | read | Retrieves a single project from CentralStationCRM. |
| [List Projects](actions/list-projects.md) | read | Retrieves all available projects from CentralStationCRM. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in CentralStationCRM. |

### Protocol

| Action | Operation | Description |
| --- | --- | --- |
| [Create Protocol](actions/create-protocol.md) | create | Creates a new protocol in CentralStationCRM. |
| [Get Protocol](actions/get-protocol.md) | read | Retrieves a single protocol from CentralStationCRM. |
| [List Protocols](actions/list-protocols.md) | read | Retrieves all available protocols from CentralStationCRM. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Records](actions/search-records.md) | read | Finds matching records in CentralStationCRM by search term. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in CentralStationCRM. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from CentralStationCRM. |
| [Get Task](actions/get-task.md) | read | Retrieves a single task from CentralStationCRM. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all available tasks from CentralStationCRM. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in CentralStationCRM. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from CentralStationCRM. |
| [Get User](actions/get-user.md) | read | Retrieves a single user from CentralStationCRM. |
| [List Users](actions/list-users.md) | read | Retrieves all available users from CentralStationCRM. |
| [Search Users](actions/search-users.md) | read | Finds users in CentralStationCRM by search term. |

