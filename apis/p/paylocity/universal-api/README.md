# <img src="https://images.mindcloud.co/apps/icons/paylocity-icon_1782394126500.png" alt="Paylocity logo" width="28" height="28"> Paylocity: Universal API

All-in-one Modern HR and Payroll Software

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paylocity/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employees](actions/list-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paylocity/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read | Retrieves the list of employees of a company |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Information](actions/get-company-information.md) | read |  |
| [Get Company Shifts](actions/get-company-shifts.md) | read |  |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee Punch](actions/create-employee-punch.md) | create |  |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employee Punch Detail](actions/get-employee-punch-detail.md) | read |  |
| [Get Employee Shifts](actions/get-employee-shifts.md) | read |  |

