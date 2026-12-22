# <img src="https://images.mindcloud.co/apps/icons/images-2_1774553554488.png" alt="Clockodo logo" width="28" height="28"> Clockodo: Universal API

Clockodo time tracking and work-time API wrapper.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clockodo/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clockodo.com/
- **Vendor API docs:** https://www.clockodo.com/en/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Services](actions/list-services.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clockodo/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Clock

| Action | Operation | Description |
| --- | --- | --- |
| [Change Duration](actions/change-duration.md) | update | Updates the clock duration in your Clockodo account. |
| [Get Currently Running Entries](actions/get-currently-running-entries.md) | read | Retrieves currently running entries from your Clockodo account. |
| [Start Clock](actions/start-clock.md) | create | Starts the clock in your Clockodo account. |
| [Stop Clock](actions/stop-clock.md) | delete | Stops the clock in your Clockodo account. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in your Clockodo account. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes a customer from your Clockodo account. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from your Clockodo account. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from your Clockodo account. |
| [Update Customer](actions/update-customer.md) | update | Updates a customer in your Clockodo account. |

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entry](actions/create-entry.md) | create | Creates a time entry in your Clockodo account. |
| [Delete Entry](actions/delete-entry.md) | delete | Deletes a time entry from your Clockodo account. |
| [Get Entry](actions/get-entry.md) | read | Retrieves a time entry from your Clockodo account. |
| [List Entries](actions/list-entries.md) | read | Retrieves time entries from your Clockodo account. |
| [Update Entry](actions/update-entry.md) | update | Updates a time entry in your Clockodo account. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in your Clockodo account. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from your Clockodo account. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from your Clockodo account. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Clockodo account. |
| [Update Project](actions/update-project.md) | update | Updates a project in your Clockodo account. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a service in your Clockodo account. |
| [Delete Service](actions/delete-service.md) | delete | Deletes a service from your Clockodo account. |
| [Get Service](actions/get-service.md) | read | Retrieves a service from your Clockodo account. |
| [List Services](actions/list-services.md) | read | Retrieves services from your Clockodo account. |
| [Update Service](actions/update-service.md) | update | Updates a service in your Clockodo account. |

