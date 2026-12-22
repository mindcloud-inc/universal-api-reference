# <img src="https://images.mindcloud.co/apps/icons/g-iriton_1776089663793.png" alt="GIRITON logo" width="28" height="28"> GIRITON: Universal API

Manage attendance, shifts, HR records, and projects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gIRITON/latest
- **Category:** Human Resources / HRIS
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://giriton.com
- **Vendor API docs:** https://rest.giriton.com/apidoc/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Attendance Activities](actions/list-attendance-activities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/list-attendance-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Attendance Activities](actions/list-attendance-activities.md) | read | Retrieves available attendance activities from GIRITON. |

### Attendance Records

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Attendance Event](actions/create-or-update-attendance-event.md) | update | Creates or updates an attendance event in GIRITON. |
| [Delete Attendance Event](actions/delete-attendance-event.md) | delete | Deletes an attendance event from GIRITON. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Categories](actions/list-project-categories.md) | read | Retrieves all project categories from GIRITON. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a specific document from GIRITON. |
| [Get Document Data](actions/get-document-data.md) | read | Retrieves data for a specific GIRITON document. |
| [List Documents](actions/list-documents.md) | read | Retrieves a list of documents from GIRITON. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves a specific person from GIRITON. |
| [List Users Employed Between Dates](actions/list-users-employed-between-dates.md) | read | Retrieves users employed during a selected GIRITON date range. |
| [List Users Employed On Date](actions/list-users-employed-on-date.md) | read | Retrieves users employed on a selected GIRITON date. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read | Retrieves a list of departments from GIRITON. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agenda](actions/get-agenda.md) | read | Retrieves a specific agenda from GIRITON. |
| [List Agendas](actions/list-agendas.md) | read | Retrieves a list of agendas from GIRITON. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects active on a selected GIRITON date. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agenda Record](actions/get-agenda-record.md) | read | Retrieves a specific record from a GIRITON agenda. |
| [List Agenda Records](actions/list-agenda-records.md) | read | Retrieves records from a specific GIRITON agenda. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Shifts](actions/list-shifts.md) | read | Retrieves a list of shifts from GIRITON. |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [Add Vacation](actions/add-vacation.md) | create | Creates a new vacation entry in GIRITON. |

### Time Off Requests

| Action | Operation | Description |
| --- | --- | --- |
| [List Attendance Requests](actions/list-attendance-requests.md) | read | Retrieves a list of attendance requests from GIRITON. |

### Timesheets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Business Trip](actions/create-or-update-business-trip.md) | update | Creates or updates a business trip in GIRITON. |
| [Get Person Attendance Data](actions/get-person-attendance-data.md) | read | Retrieves configured attendance data for one GIRITON person. |
| [List Attendance Data](actions/list-attendance-data.md) | read | Retrieves configured attendance data from GIRITON. |
| [List Closed Attendance](actions/list-closed-attendance.md) | read | Retrieves closed attendance records for a selected GIRITON month. |
| [List Users Activity](actions/list-users-activity.md) | read | Retrieves user attendance activity for a selected GIRITON day. |

