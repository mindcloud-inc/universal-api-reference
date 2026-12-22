# <img src="https://images.mindcloud.co/apps/icons/b9ff306c-d185-4b4a-9176-fff1a71ae5e6-2_1774962782532.png" alt="HoorayHR logo" width="28" height="28"> HoorayHR: Universal API

Manage personnel files, leave, contracts, time tracking, and teams

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hoorayHR/latest
- **Category:** Human Resources / HRIS
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hoorayhr.io/
- **Vendor API docs:** https://api.hoorayhr.io/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoorayHR/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Attendance Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendance Report](actions/get-attendance-report.md) | read | Retrieves an attendance report from HoorayHR. |

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability](actions/get-availability.md) | read | Retrieves an availability record from HoorayHR. |
| [List Availabilities](actions/list-availabilities.md) | read | Retrieves employee availability records from HoorayHR. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contract](actions/get-contract.md) | read | Retrieves an employment contract from HoorayHR. |

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contracts](actions/list-contracts.md) | read | Retrieves employment contract records from HoorayHR. |

### Employment Term

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employment Term](actions/get-employment-term.md) | read | Retrieves an employment term from HoorayHR. |

### Employment Term Assignments

| Action | Operation | Description |
| --- | --- | --- |
| [List Employment Term Assignments](actions/list-employment-term-assignments.md) | read | Retrieves employment term assignments from HoorayHR. |

### Employment Terms

| Action | Operation | Description |
| --- | --- | --- |
| [List Employment Terms](actions/list-employment-terms.md) | read | Retrieves employment term records from HoorayHR. |

### Entities

| Action | Operation | Description |
| --- | --- | --- |
| [List Entities](actions/list-entities.md) | read | Retrieves company entity records from HoorayHR. |

### External Leave Types

| Action | Operation | Description |
| --- | --- | --- |
| [List External Leave Types](actions/list-external-leave-types.md) | read | Retrieves external leave types from HoorayHR. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Get Label](actions/get-label.md) | read | Retrieves a label record from HoorayHR. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves label records from the HoorayHR account. |

### Leave Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Leave Type](actions/get-leave-type.md) | read | Retrieves a leave type from HoorayHR. |

### Leave Types

| Action | Operation | Description |
| --- | --- | --- |
| [List Leave Types](actions/list-leave-types.md) | read | Retrieves leave type records from HoorayHR. |

### Sick Leave Dossiers

| Action | Operation | Description |
| --- | --- | --- |
| [List Sick Leave Dossiers](actions/list-sick-leave-dossiers.md) | read | Retrieves sick leave dossiers from HoorayHR. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get Teams Information by User ID](actions/get-teams-information-by-user-id.md) | read | Retrieves team information for a user from HoorayHR. |
| [List Teams Information](actions/list-teams-information.md) | read | Retrieves company team information from HoorayHR. |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Off](actions/list-time-off.md) | read | Retrieves time off records from HoorayHR. |

### Time Zones

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves time zone records from HoorayHR. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves an employee record from HoorayHR. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves employee records from the HoorayHR directory. |

### Work Location Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Location Categories](actions/list-work-location-categories.md) | read | Retrieves work location categories from HoorayHR. |

### Working Today

| Action | Operation | Description |
| --- | --- | --- |
| [Get Working Today Overview](actions/get-working-today-overview.md) | read | Retrieves a working today overview from HoorayHR. |

