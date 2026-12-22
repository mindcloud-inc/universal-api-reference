# <img src="https://images.mindcloud.co/apps/icons/clio-icon_1773183115534.png" alt="Clio Manage logo" width="28" height="28"> Clio Manage: Universal API

Manage contacts, matters, tasks, notes, and calendar entries

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clio/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clio.com/manage/
- **Vendor API docs:** https://docs.developers.clio.com/api-docs/clio-manage/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clio/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (35)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Clio Manage by activity ID. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from your Clio Manage account. |

### Activity Description

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Description](actions/get-activity-description.md) | read | Retrieves an activity description from Clio Manage by ID. |
| [List Activity Descriptions](actions/list-activity-descriptions.md) | read | Retrieves activity descriptions from Clio Manage. |

### Activity Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Rate](actions/get-activity-rate.md) | read | Retrieves an activity rate from Clio Manage by ID. |
| [List Activity Rates](actions/list-activity-rates.md) | read | Retrieves activity rates from Clio Manage. |

### Allocation

| Action | Operation | Description |
| --- | --- | --- |
| [List Allocations](actions/list-allocations.md) | read | Retrieves allocations from your Clio Manage account. |

### Calendar Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Entry](actions/get-calendar-entry.md) | read | Retrieves a calendar entry from Clio Manage by entry ID. |
| [List Calendar Entries](actions/list-calendar-entries.md) | read | Retrieves calendar entries from Clio Manage. |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar Entry](actions/create-calendar-entry.md) | create | Creates a new calendar entry in Clio Manage. |

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar](actions/get-calendar.md) | read | Retrieves a calendar from Clio Manage by calendar ID. |
| [List Calendars](actions/list-calendars.md) | read | Retrieves calendars from your Clio Manage account. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Clio Manage by contact ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from your Clio Manage account. |

### Email Address

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Email Addresses](actions/list-contact-email-addresses.md) | read | Retrieves email addresses for a contact in Clio Manage. |

### Matter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Matter](actions/create-matter.md) | create | Creates a new matter in Clio Manage. |
| [Get Matter](actions/get-matter.md) | read | Retrieves a matter from Clio Manage by matter ID. |
| [List Matters](actions/list-matters.md) | read | Retrieves matters from your Clio Manage account. |
| [Update Matter](actions/update-matter.md) | update | Updates a matter in Clio Manage by matter ID. |

### Matter Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Matter Contacts](actions/list-matter-contacts.md) | read | Retrieves contacts for a matter in Clio Manage. |

### Matter Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Matter Note](actions/create-matter-note.md) | create | Creates a new matter note in Clio Manage. |

### Matter Stage

| Action | Operation | Description |
| --- | --- | --- |
| [List Matter Stages](actions/list-matter-stages.md) | read | Retrieves matter stages from Clio Manage. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Note](actions/get-note.md) | read | Retrieves a note from Clio Manage by note ID. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from your Clio Manage account. |

### Person Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Contact](actions/create-person-contact.md) | create | Creates a new person contact in Clio Manage. |
| [Update Person Contact](actions/update-person-contact.md) | update | Updates a person contact in Clio Manage by contact ID. |

### Phone Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Phone Numbers](actions/list-contact-phone-numbers.md) | read | Retrieves phone numbers for a contact in Clio Manage. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Clio Manage. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Clio Manage by task ID. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from your Clio Manage account. |
| [Update Task](actions/update-task.md) | update | Updates a task in Clio Manage by task ID. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Clio Manage. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity Description](actions/create-activity-description.md) | create | Creates a new activity description in Clio Manage. |
| [Create Activity Rate](actions/create-activity-rate.md) | create | Creates a new activity rate in Clio Manage. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Clio Manage. |

