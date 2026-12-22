# <img src="https://images.mindcloud.co/apps/icons/timewax_1776742369255.png" alt="Timewax logo" width="28" height="28"> Timewax: Universal API

Timewax is resource planning software for service organizations, with APIs for project planning, resources, clients, planning bookings, time sheets, progress, and Gantt chart data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timewax/latest
- **Category:** Productivity / Scheduling
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.timewax.com/
- **Vendor API docs:** https://timewax.atlassian.net/servicedesk/customer/portal/7/topic/a7c3f08f-024f-4dc1-9484-a92c06be3724

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authentication Token](actions/get-authentication-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timewax/actions/get-authentication-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authentication Token](actions/get-authentication-token.md) | read | Retrieves an authentication token from Timewax. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Timewax. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Timewax. |
| [List Clients](actions/list-clients.md) | read | Retrieves all clients from Timewax. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Timewax. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/create-department.md) | create | Creates a new department in Timewax. |
| [Get Department](actions/get-department.md) | read | Retrieves a department from Timewax. |
| [List Departments](actions/list-departments.md) | read | Retrieves all departments from Timewax. |
| [Update Department](actions/update-department.md) | update | Updates an existing department in Timewax. |

### Planning Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Planning Booking](actions/create-planning-booking.md) | create | Creates a new planning booking in Timewax. |
| [List Changed Planning Bookings](actions/list-changed-planning-bookings.md) | read | Retrieves changed planning bookings from Timewax by date range. |
| [List Planning Bookings](actions/list-planning-bookings.md) | read | Retrieves planning booking records from Timewax. |

### Position

| Action | Operation | Description |
| --- | --- | --- |
| [Create Position](actions/create-position.md) | create | Creates a new position in Timewax. |
| [Update Position](actions/update-position.md) | update | Updates an existing position in Timewax. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Timewax. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Timewax. |
| [List Changed Projects](actions/list-changed-projects.md) | read | Retrieves changed projects from Timewax by date range. |
| [List Inactive Projects](actions/list-inactive-projects.md) | read | Retrieves all inactive projects from Timewax. |
| [List Projects](actions/list-projects.md) | read | Retrieves all projects from Timewax. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Timewax. |

### Project Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Activity](actions/create-project-activity.md) | create | Creates a new project activity in Timewax. |
| [Get Project Activity](actions/get-project-activity.md) | read | Retrieves a project activity from Timewax. |
| [List Project Activities](actions/list-project-activities.md) | read | Retrieves all project activities from Timewax. |
| [Update Project Activity](actions/update-project-activity.md) | update | Updates an existing project activity in Timewax. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in Timewax. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from Timewax. |
| [List Resources](actions/list-resources.md) | read | Retrieves all resource records from Timewax. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Timewax. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Timewax. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entry records from Timewax. |

