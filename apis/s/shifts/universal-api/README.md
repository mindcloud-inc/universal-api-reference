# <img src="https://images.mindcloud.co/apps/icons/shifts_1776088899372.png" alt="7shifts logo" width="28" height="28"> 7shifts: Universal API

Restaurant workforce platform for scheduling, time punches, labor, user, role, department, and location data through the 7shifts API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shifts/latest
- **Category:** Productivity / Scheduling
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.7shifts.com
- **Vendor API docs:** https://developers.7shifts.com/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Contacts](actions/get-user-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shifts/actions/get-user-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Assignments](actions/list-assignments.md) | read | Lists a user's assignments in 7shifts. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Lists the company records in 7shifts. |
| [Retrieve Company](actions/retrieve-company.md) | read | Retrieves a company record from 7shifts. |
| [Retrieve Labor Settings](actions/retrieve-labor-settings.md) | read | Retrieves company labor settings from 7shifts. |

### Compensations

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Wage](actions/create-user-wage.md) | create | Creates a new user wage in 7shifts. |
| [List User Wages](actions/list-user-wages.md) | read | Lists a user's wages in 7shifts. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Contacts](actions/get-user-contacts.md) | read | Lists the user contacts in 7shifts. |
| [Retrieve User Contact](actions/retrieve-user-contact.md) | read | Retrieves a user contact from 7shifts. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Department](actions/create-department.md) | create | Creates a new department in 7shifts. |
| [List Departments](actions/list-departments.md) | read | Lists the department records in 7shifts. |
| [Retrieve Department](actions/retrieve-department.md) | read | Retrieves current department details from 7shifts. |
| [Update Department](actions/update-department.md) | update | Updates an existing department in 7shifts. |

### Employment Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employment Record](actions/create-employment-record.md) | create | Creates a new employment record in 7shifts. |
| [List Employment Records](actions/list-employment-records.md) | read | Lists the employment records in 7shifts. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in 7shifts. |
| [List Locations](actions/list-locations.md) | read | Lists the location records in 7shifts. |
| [List Users Authorized Locations](actions/list-users-authorized-locations.md) | read | Lists a user's authorized locations in 7shifts. |
| [Retrieve Location](actions/retrieve-location.md) | read | Retrieves current location details from 7shifts. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in 7shifts. |

### Role Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role Assignment](actions/create-role-assignment.md) | create | Creates a role assignment in 7shifts. |
| [List Role Assignments](actions/list-role-assignments.md) | read | Lists a user's role assignments in 7shifts. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a new role in 7shifts. |
| [List Roles](actions/list-roles.md) | read | Lists the role records in 7shifts. |
| [Retrieve Role](actions/retrieve-role.md) | read | Retrieves current role details from 7shifts. |
| [Update Role](actions/update-role.md) | update | Updates an existing role in 7shifts. |

### Shift

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shift](actions/create-shift.md) | create | Creates a new shift in 7shifts. |
| [Delete Shift](actions/delete-shift.md) | delete | Deletes an existing shift from 7shifts. |
| [List Shifts](actions/list-shifts.md) | read | Lists the shift records in 7shifts. |
| [Retrieve Shift](actions/retrieve-shift.md) | read | Retrieves current shift details from 7shifts. |
| [Update Shift](actions/update-shift.md) | update | Updates an existing shift in 7shifts. |

### Time Punch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Punch](actions/create-time-punch.md) | create | Creates a new time punch in 7shifts. |
| [List Time Punches](actions/list-time-punches.md) | read | Lists the time punches in 7shifts. |
| [Retrieve Time Punch](actions/retrieve-time-punch.md) | read | Retrieves a time punch from 7shifts. |
| [Update Time Punch](actions/update-time-punch.md) | update | Updates an existing time punch in 7shifts. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in 7shifts. |
| [Deactivate User](actions/deactivate-user.md) | delete | Deactivates an existing user in 7shifts. |
| [List Users](actions/list-users.md) | read | Lists the user records in 7shifts. |
| [Retrieve Identity](actions/retrieve-identity.md) | read | Retrieves current identity details from 7shifts. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves current user details from 7shifts. |
| [Update User](actions/update-user.md) | update | Updates an existing user in 7shifts. |

