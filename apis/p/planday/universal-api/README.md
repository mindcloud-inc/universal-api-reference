# <img src="https://images.mindcloud.co/apps/icons/planday_1774905125162.png" alt="Planday logo" width="28" height="28"> Planday: Universal API

Manage staff, schedules, absences, and punch clock data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/planday/latest
- **Category:** Productivity / Scheduling
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.planday.com
- **Vendor API docs:** https://openapi.planday.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Portal Information](actions/get-portal-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planday/actions/get-portal-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Absence Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Absence Request](actions/create-absence-request.md) | create | Creates a new absence request in Planday. |
| [List Absence Requests](actions/list-absence-requests.md) | read | Retrieves a list of absence requests from Planday. |

### Absence Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Absence Types](actions/list-absence-types.md) | read | Retrieves a list of absence types from Planday. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/create-department.md) | create | Creates a new department in Planday. |
| [Get Department](actions/get-department.md) | read | Retrieves an existing department from Planday. |
| [List Departments](actions/list-departments.md) | read | Retrieves a list of departments from Planday. |
| [Update Department](actions/update-department.md) | update | Updates an existing department in Planday. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee](actions/create-employee.md) | create | Creates a new employee in Planday. |
| [Deactivate Employee](actions/deactivate-employee.md) | update | Deactivates an existing employee in Planday. |
| [Get Employee](actions/get-employee.md) | read | Retrieves an existing employee from Planday. |
| [List Deactivated Employees](actions/list-deactivated-employees.md) | read | Retrieves a list of deactivated employees from Planday. |
| [List Department Employees](actions/list-department-employees.md) | read | Retrieves employees in a Planday department. |
| [List Employees](actions/list-employees.md) | read | Retrieves a list of employees from Planday. |
| [Reactivate Employee](actions/reactivate-employee.md) | update | Reactivates a deactivated employee in Planday. |
| [Update Employee](actions/update-employee.md) | update | Updates an existing employee in Planday. |

### Employee Shift

| Action | Operation | Description |
| --- | --- | --- |
| [List Today's Employee Shifts](actions/list-todays-employee-shifts.md) | read | Retrieves today's employee shifts from Planday. |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portal Information](actions/get-portal-information.md) | read | Retrieves basic portal details from Planday. |

### Position

| Action | Operation | Description |
| --- | --- | --- |
| [Create Position](actions/create-position.md) | create | Creates a new position in Planday. |
| [Get Position](actions/get-position.md) | read | Retrieves an existing position from Planday. |
| [List Positions](actions/list-positions.md) | read | Retrieves a list of positions from Planday. |
| [Update Position](actions/update-position.md) | update | Updates an existing position in Planday. |

### Punch Clock Shift

| Action | Operation | Description |
| --- | --- | --- |
| [List Punch Clock Records](actions/list-punch-clock-records.md) | read | Retrieves punch clock records from Planday. |

### Shift

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Shift](actions/assign-shift.md) | update | Assigns an employee to a shift in Planday. |
| [Create Shift](actions/create-shift.md) | create | Creates a new shift in Planday. |
| [Delete Shift](actions/delete-shift.md) | delete | Deletes an existing shift from Planday. |
| [Get Shift](actions/get-shift.md) | read | Retrieves an existing shift from Planday. |
| [List Shifts](actions/list-shifts.md) | read | Retrieves a list of shifts from Planday. |
| [Update Shift](actions/update-shift.md) | update | Updates an existing shift in Planday. |

### Shift Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Shift Statuses](actions/list-shift-statuses.md) | read | Retrieves a list of shift statuses from Planday. |

### Shift Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Shift Types](actions/list-shift-types.md) | read | Retrieves a list of shift types from Planday. |

