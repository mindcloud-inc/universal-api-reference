# <img src="https://images.mindcloud.co/apps/icons/team-book_1775668709040.png" alt="TeamBook logo" width="28" height="28"> TeamBook: Universal API

TeamBook is a resource planning and scheduling platform for projects, teams, bookings, clients, tasks, capacity tracking, and actual logs. This wrapper targets TeamBook's public REST API and currently focuses on the provable public surface around projects, users, bookings, clients, teams, tasks, and actual logs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teamBook/latest
- **Category:** Productivity / Project Management
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://web.teambookapp.com
- **Vendor API docs:** https://kb.teambookapp.com/en/article/teambook-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamBook/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Actual Log

| Action | Operation | Description |
| --- | --- | --- |
| [Create Actual Logs](actions/create-actual-logs.md) | create | Creates new actual logs in TeamBook. |
| [List Actual Logs](actions/list-actual-logs.md) | read | Retrieves actual log records from TeamBook. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in TeamBook. |
| [Delete Booking](actions/delete-booking.md) | delete | Deletes an existing booking from TeamBook. |
| [Get Booking](actions/get-booking.md) | read | Retrieves detailed booking information from TeamBook. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves all booking records from TeamBook. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in TeamBook. |
| [Get Client](actions/get-client.md) | read | Retrieves detailed client information from TeamBook. |
| [List Clients](actions/list-clients.md) | read | Retrieves all client records from TeamBook. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in TeamBook. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from TeamBook. |
| [Get Project](actions/get-project.md) | read | Retrieves detailed project information from TeamBook. |
| [List Projects](actions/list-projects.md) | read | Retrieves all project records from TeamBook. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in TeamBook. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from TeamBook. |
| [Get Task](actions/get-task.md) | read | Retrieves detailed task information from TeamBook. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all task records from TeamBook. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves detailed team information from TeamBook. |
| [List Teams](actions/list-teams.md) | read | Retrieves all team records from TeamBook. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in TeamBook. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from TeamBook. |
| [Get User](actions/get-user.md) | read | Retrieves detailed user information from TeamBook. |
| [List Users](actions/list-users.md) | read | Retrieves all user records from TeamBook. |

