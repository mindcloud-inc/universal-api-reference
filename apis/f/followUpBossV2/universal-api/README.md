# <img src="https://images.mindcloud.co/apps/icons/follow-up-boss_1773333786447.png" alt="Follow Up Boss logo" width="28" height="28"> Follow Up Boss: Universal API

Manage real estate leads, tasks, appointments, and communication

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/followUpBossV2/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.followupboss.com
- **Vendor API docs:** https://docs.followupboss.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/get-current-user/run" \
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
| [Create Event](actions/create-event.md) | create | Creates a new event in Follow Up Boss. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Follow Up Boss. |

### Appointments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Appointment](actions/create-appointment.md) | create | Creates a new appointment in Follow Up Boss. |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves an appointment from Follow Up Boss. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves appointments from Follow Up Boss. |
| [Update Appointment](actions/update-appointment.md) | update | Updates an existing appointment in Follow Up Boss. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Check Duplicate Person](actions/check-duplicate-person.md) | read | Finds duplicate people in Follow Up Boss by email or phone. |
| [Create Person](actions/create-person.md) | create | Creates a new person in Follow Up Boss. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Follow Up Boss. |
| [List Events](actions/list-events.md) | read | Retrieves events from Follow Up Boss. |
| [List People](actions/list-people.md) | read | Retrieves people from Follow Up Boss. |
| [List Unclaimed People](actions/list-unclaimed-people.md) | read | Retrieves unclaimed people from Follow Up Boss. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Follow Up Boss. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Follow Up Boss. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Follow Up Boss. |
| [Get Note](actions/get-note.md) | read | Retrieves a note from Follow Up Boss. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in Follow Up Boss. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Follow Up Boss. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Follow Up Boss. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Follow Up Boss. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Follow Up Boss. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Follow Up Boss. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Follow Up Boss. |
| [List Users](actions/list-users.md) | read | Retrieves users from Follow Up Boss. |

