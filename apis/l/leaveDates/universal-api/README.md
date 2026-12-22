# <img src="https://images.mindcloud.co/apps/icons/leave-dates_1774881850533.png" alt="Leave Dates logo" width="28" height="28"> Leave Dates: Universal API

Manage staff leave, calendars, and time off requests

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leaveDates/latest
- **Category:** Human Resources / HRIS
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.leavedates.com
- **Vendor API docs:** https://api.leavedates.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Companies](actions/list-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leaveDates/actions/list-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Allowance Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Allowance Type](actions/create-allowance-type.md) | create | Creates a new allowance type in Leave Dates. |
| [Delete Allowance Type](actions/delete-allowance-type.md) | delete | Deletes an existing allowance type from Leave Dates. |
| [Get Allowance Type](actions/get-allowance-type.md) | read | Retrieves an allowance type from Leave Dates. |
| [List Allowance Types](actions/list-allowance-types.md) | read | Retrieves allowance types for a company in Leave Dates. |
| [Update Allowance Type](actions/update-allowance-type.md) | update | Updates an existing allowance type in Leave Dates. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves companies available to the authenticated user in Leave Dates. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves country names from Leave Dates. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Add Department](actions/add-department.md) | create | Creates a new department in Leave Dates. |
| [Delete Department](actions/delete-department.md) | delete | Deletes an existing department from Leave Dates. |
| [List Departments](actions/list-departments.md) | read | Retrieves departments for a company in Leave Dates. |
| [Update Department](actions/update-department.md) | update | Updates an existing department in Leave Dates. |

### Employment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Employment](actions/add-employment.md) | create | Creates a new employment in Leave Dates. |
| [Delete Employment](actions/delete-employment.md) | delete | Deletes an existing employment from Leave Dates. |
| [Get Employment](actions/get-employment.md) | read | Retrieves employment details from Leave Dates. |
| [List Employments](actions/list-employments.md) | read | Retrieves employment records for a company in Leave Dates. |
| [Update Employment](actions/update-employment.md) | update | Updates an existing employment in Leave Dates. |

### Employment Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employment Report](actions/get-employment-report.md) | read | Retrieves employment report rows from Leave Dates. |

### Leave Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Leave Type](actions/create-leave-type.md) | create | Creates a new leave type in Leave Dates. |
| [Delete Leave Type](actions/delete-leave-type.md) | delete | Deletes an existing leave type from Leave Dates. |
| [List Leave Types](actions/list-leave-types.md) | read | Retrieves leave types for a company in Leave Dates. |
| [Update Leave Type](actions/update-leave-type.md) | update | Updates an existing leave type in Leave Dates. |

