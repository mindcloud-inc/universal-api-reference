# <img src="https://images.mindcloud.co/apps/icons/q-ds_1774455859130.png" alt="QDS logo" width="28" height="28"> QDS: Universal API

Manage clients, surveys, employees, and service quality in QDS

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qDS/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.qualitydrivensoftware.com
- **Vendor API docs:** https://qdsapp.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Roles](actions/list-roles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qDS/actions/list-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create |  |
| [Get Client](actions/get-client.md) | read | Retrieves a client from QDS by ID. |
| [List Clients](actions/list-clients.md) | read | Retrieves a list of clients from QDS. |
| [Update Client](actions/update-client.md) | update |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee](actions/get-employee.md) | read | Retrieves an employee from QDS by ID. |
| [List Employees](actions/list-employees.md) | read | Retrieves a list of employees from QDS. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue](actions/get-issue.md) | read |  |
| [List Active Complaint Issues](actions/list-active-complaint-issues.md) | read |  |
| [List Issues](actions/list-issues.md) | read |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard Report](actions/get-dashboard-report.md) | read |  |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read |  |

### Satisfaction Responses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Survey](actions/get-survey.md) | read |  |
| [List Reviews](actions/list-reviews.md) | read |  |
| [List Surveys](actions/list-surveys.md) | read |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Templates](actions/list-survey-templates.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

