# <img src="https://images.mindcloud.co/apps/icons/e-termin_1773953277846.png" alt="eTermin logo" width="28" height="28"> eTermin: Universal API

eTermin is an online appointment scheduling platform with a REST API for calendars, appointments, contacts, services, availability, and schedule management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eTermin/latest
- **Category:** Productivity / Scheduling
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.etermin.net
- **Vendor API docs:** https://www.etermin.net/online-terminplaner-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Calendars](actions/list-calendars.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in eTermin. |
| [Delete Appointment](actions/delete-appointment.md) | delete | Deletes an existing appointment from eTermin. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointments from eTermin. |
| [List Deleted Appointments](actions/list-deleted-appointments.md) | read | Retrieves deleted appointments from eTermin. |
| [Sync Appointments](actions/sync-appointments.md) | read | Retrieves appointment changes from eTermin using a sync token. |
| [Update Appointment](actions/update-appointment.md) | update | Updates an existing appointment in eTermin. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar](actions/create-calendar.md) | create | Creates a new calendar in eTermin. |
| [Delete Calendar](actions/delete-calendar.md) | delete | Deletes an existing calendar from eTermin. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from eTermin. |
| [Update Calendar](actions/update-calendar.md) | update | Updates an existing calendar in eTermin. |

### Calendar Absence

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar Absence](actions/create-calendar-absence.md) | create | Creates a new calendar absence in eTermin. |
| [Delete Calendar Absence](actions/delete-calendar-absence.md) | delete | Deletes an existing calendar absence from eTermin. |
| [List Calendar Absences](actions/list-calendar-absences.md) | read | Retrieves calendar absences from eTermin. |
| [Update Calendar Absence](actions/update-calendar-absence.md) | update | Updates an existing calendar absence in eTermin. |

### Calendar Return Time

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Return Times](actions/list-calendar-return-times.md) | read | Retrieves calendar return times from eTermin. |

### Calendar Service

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Calendar Services](actions/assign-calendar-services.md) | create | Assigns services to a calendar in eTermin. |
| [List Calendar Services](actions/list-calendar-services.md) | read | Retrieves services assigned to a calendar in eTermin. |
| [Unassign Calendar Services](actions/unassign-calendar-services.md) | delete | Removes services from a calendar in eTermin. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in eTermin. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from eTermin. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from eTermin. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in eTermin. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a new service in eTermin. |
| [Delete Service](actions/delete-service.md) | delete | Deletes an existing service from eTermin. |
| [List Services](actions/list-services.md) | read | Retrieves services from eTermin. |
| [Update Service](actions/update-service.md) | update | Updates an existing service in eTermin. |

### Service Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Calendars](actions/list-service-calendars.md) | read | Retrieves calendars assigned to a service in eTermin. |

### Service Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service Group](actions/create-service-group.md) | create | Creates a new service group in eTermin. |
| [Delete Service Group](actions/delete-service-group.md) | delete | Deletes an existing service group from eTermin. |
| [List Service Groups](actions/list-service-groups.md) | read | Retrieves service groups from eTermin. |
| [Update Service Group](actions/update-service-group.md) | update | Updates an existing service group in eTermin. |

### Time Slot

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Time Slots](actions/list-available-time-slots.md) | read | Retrieves available time slots from eTermin. |

### Working Time

| Action | Operation | Description |
| --- | --- | --- |
| [Create Working Times](actions/create-working-times.md) | create | Creates new working times in eTermin. |
| [Delete Working Times](actions/delete-working-times.md) | delete | Deletes existing working times from eTermin. |
| [List Working Times](actions/list-working-times.md) | read | Retrieves working times from eTermin. |
| [Update Working Times](actions/update-working-times.md) | update | Updates existing working times in eTermin. |

### Working Time Date

| Action | Operation | Description |
| --- | --- | --- |
| [Create Working Times by Date](actions/create-working-times-by-date.md) | create | Creates working times by date in eTermin. |
| [Delete Working Times by Date](actions/delete-working-times-by-date.md) | delete | Deletes working times by date from eTermin. |
| [List Working Times by Date](actions/list-working-times-by-date.md) | read | Retrieves working times by date from eTermin. |
| [Update Working Times by Date](actions/update-working-times-by-date.md) | update | Updates working times by date in eTermin. |

