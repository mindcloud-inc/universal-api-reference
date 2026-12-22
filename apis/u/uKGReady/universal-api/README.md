# <img src="https://images.mindcloud.co/apps/icons/u-kgready-icon_1782394617480.jpg" alt="UKG Ready logo" width="28" height="28"> UKG Ready: Universal API

UKG Ready through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uKGReady/latest
- **Category:** Human Resources / HRIS
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://secure7.saashr.com/ta/docs/rest/public/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employees](actions/list-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Branches

| Action | Operation | Description |
| --- | --- | --- |
| [List Cost Centers](actions/list-cost-centers.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Assignments](actions/get-account-assignments.md) | read |  |
| [Get Employee](actions/get-employee.md) | read |  |
| [Get Employee Attendance](actions/get-employee-attendance.md) | read |  |
| [Get Employee Badges](actions/get-employee-badges.md) | read |  |
| [Get Employee Contact](actions/get-employee-contact.md) | read |  |
| [Get Employee Demographics](actions/get-employee-demographics.md) | read |  |
| [Get Employee Detail](actions/get-employee-detail.md) | read |  |
| [Get Employee Pay Info](actions/get-employee-pay-info.md) | read |  |
| [Get Employee Profiles](actions/get-employee-profiles.md) | read |  |
| [List Employee Time Entries](actions/list-employee-time-entries.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |
| [List Jobs](actions/list-jobs.md) | read |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Compensation per company](actions/get-compensation-per-company.md) | read |  |

### Payrolls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pay Types](actions/get-pay-types.md) | read |  |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Punches](actions/create-time-punches.md) | create |  |
| [Delete Time Entry](actions/delete-time-entry.md) | delete |  |
| [List Time Entries](actions/list-time-entries.md) | read |  |
| [Update Time Entries](actions/update-time-entries.md) | update |  |

