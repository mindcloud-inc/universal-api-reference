# <img src="https://images.mindcloud.co/apps/icons/craftboxx-icon_1775684996510.jpeg" alt="Craftboxx logo" width="28" height="28"> Craftboxx: Universal API

Craftboxx is field service and job-planning software for trades businesses, covering projects, assignments, customers, staff, time tracking, materials, tools, vehicles, and site documentation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/craftboxx/latest
- **Category:** Support / Field Service
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.craftboxx.de/
- **Vendor API docs:** https://api.craftboxx.de/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employees](actions/list-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/craftboxx/actions/list-employees/run" \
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

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Access Token](actions/create-access-token.md) | create | Creates and returns a Craftboxx access token. |

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create | Creates an article in Craftboxx. |
| [Get Article](actions/get-article.md) | read | Returns a specific article from Craftboxx. |
| [List Articles](actions/list-articles.md) | read | Returns articles from Craftboxx. |
| [Update Article](actions/update-article.md) | update | Updates an article in Craftboxx. |

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assignment](actions/create-assignment.md) | create | Creates an assignment in Craftboxx. |
| [Get Assignment](actions/get-assignment.md) | read | Returns a specific assignment from Craftboxx. |
| [List Assignments](actions/list-assignments.md) | read | Returns assignments from Craftboxx. |
| [Update Assignment](actions/update-assignment.md) | update | Updates an assignment in Craftboxx. |

### Assignment Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check Assignment Availability](actions/check-assignment-availability.md) | read | Returns unavailable assignment master data for a date range from Craftboxx. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in Craftboxx. |
| [Get Customer](actions/get-customer.md) | read | Returns a specific customer from Craftboxx. |
| [List Customers](actions/list-customers.md) | read | Returns customers from Craftboxx. |
| [Update Customer](actions/update-customer.md) | update | Updates a customer in Craftboxx. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee](actions/create-employee.md) | create | Creates an employee in Craftboxx. |
| [Get Employee](actions/get-employee.md) | read | Returns a specific employee from Craftboxx. |
| [List Employees](actions/list-employees.md) | read | Returns employees from Craftboxx. |
| [Update Employee](actions/update-employee.md) | update | Updates an employee in Craftboxx. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in Craftboxx. |
| [Get Project](actions/get-project.md) | read | Returns a specific project from Craftboxx. |
| [List Projects](actions/list-projects.md) | read | Returns projects from Craftboxx. |
| [Update Project](actions/update-project.md) | update | Updates a project in Craftboxx. |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timesheet](actions/create-timesheet.md) | create | Creates a timesheet in Craftboxx. |
| [Get Timesheet](actions/get-timesheet.md) | read | Returns a specific timesheet from Craftboxx. |
| [List Timesheets](actions/list-timesheets.md) | read | Returns timesheets from Craftboxx. |
| [Update Timesheet](actions/update-timesheet.md) | update | Updates a timesheet in Craftboxx. |

