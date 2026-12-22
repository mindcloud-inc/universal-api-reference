# <img src="https://images.mindcloud.co/apps/icons/deputy_1773771693125.png" alt="Deputy logo" width="28" height="28"> Deputy: Universal API

Schedule staff, track time, and manage leave with Deputy

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deputy/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.deputy.com
- **Vendor API docs:** https://developer.deputy.com/docs/getting-started-with-the-deputy-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employees](actions/list-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deputy/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a single contact from Deputy. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves the contact list from Deputy. |
| [Search Contacts](actions/search-contacts.md) | read | Finds matching contact records in Deputy. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves the country list from Deputy. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves a single custom field from Deputy. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves the custom field list from Deputy. |
| [Search Custom Fields](actions/search-custom-fields.md) | read | Finds matching custom fields in Deputy. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee](actions/create-employee.md) | create | Creates a new employee in Deputy. |
| [Get Employee](actions/get-employee.md) | read | Retrieves a single employee from Deputy. |
| [List Employees](actions/list-employees.md) | read | Retrieves the employee list from Deputy. |
| [Search Employees](actions/search-employees.md) | read | Finds matching employee records in Deputy. |

### Employee Pay Condition

| Action | Operation | Description |
| --- | --- | --- |
| [List Employee Pay Conditions](actions/list-employee-pay-conditions.md) | read | Retrieves employee pay conditions from Deputy. |

### Labor Model Rule

| Action | Operation | Description |
| --- | --- | --- |
| [List Labor Model Rules](actions/list-labor-model-rules.md) | read | Retrieves labor model rules from Deputy. |

### Leave Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Leave Request](actions/create-leave-request.md) | create | Creates a new leave request in Deputy. |
| [Get Leave Request](actions/get-leave-request.md) | read | Retrieves a single leave request from Deputy. |
| [List Leave Requests](actions/list-leave-requests.md) | read | Retrieves the leave request list from Deputy. |
| [Search Leave Requests](actions/search-leave-requests.md) | read | Finds matching leave requests in Deputy. |

### Sales Metric

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Data](actions/list-sales-data.md) | read | Retrieves raw sales metrics from Deputy. |

### Shift

| Action | Operation | Description |
| --- | --- | --- |
| [Add Shift](actions/add-shift.md) | create | Creates a new shift in Deputy. |
| [List Shifts](actions/list-shifts.md) | read | Retrieves the shift list from Deputy. |

### State

| Action | Operation | Description |
| --- | --- | --- |
| [List States](actions/list-states.md) | read | Retrieves the state list from Deputy. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timesheet Details](actions/get-timesheet-details.md) | read | Retrieves detailed timesheet data from Deputy. |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves the timesheet list from Deputy. |

### Timesheet Pay Return

| Action | Operation | Description |
| --- | --- | --- |
| [List Timesheet Pay Returns](actions/list-timesheet-pay-returns.md) | read | Retrieves timesheet pay returns from Deputy. |

