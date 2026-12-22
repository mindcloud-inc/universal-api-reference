# <img src="https://images.mindcloud.co/apps/icons/eventgeek-circa-icon-square_1776793294979.png" alt="EventGeek logo" width="28" height="28"> EventGeek: Universal API

Circa API integration for managing events, contacts, companies, teams, event staffing, expenses, exports, and customization fields.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eventGeek/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://circa.co
- **Vendor API docs:** https://docs.circa.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventGeek/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in EventGeek. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from EventGeek. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from EventGeek by ID. |
| [List Companies](actions/list-companies.md) | read | Retrieves company records from your EventGeek account. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in EventGeek. |

### Company Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Contacts](actions/list-company-contacts.md) | read | Retrieves company contact records from EventGeek. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in EventGeek. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from EventGeek. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from EventGeek by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from your EventGeek account. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in EventGeek. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in EventGeek. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from EventGeek. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from EventGeek by ID. |
| [List Events](actions/list-events.md) | read | Retrieves event records from your EventGeek account. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in EventGeek. |

### Event Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact To Event](actions/add-contact-to-event.md) | create | Adds a contact to an event in EventGeek. |
| [Get Event Contact](actions/get-event-contact.md) | read | Retrieves an event contact from EventGeek by ID. |
| [List Event Contacts](actions/list-event-contacts.md) | read | Retrieves contacts for an event in EventGeek. |
| [Remove Contact From Event](actions/remove-contact-from-event.md) | delete | Removes a contact from an event in EventGeek. |
| [Update Event Contact](actions/update-event-contact.md) | update | Updates an event contact in EventGeek. |

### Event Contacts Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Contacts Export](actions/create-event-contacts-export.md) | create | Creates an event contacts export in EventGeek. |
| [Delete Event Contacts Export](actions/delete-event-contacts-export.md) | delete | Deletes an event contacts export from EventGeek. |
| [Get Event Contacts Export](actions/get-event-contacts-export.md) | read | Retrieves an event contacts export from EventGeek. |

### Event Expense

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Expenses](actions/list-event-expenses.md) | read | Retrieves event expense records from EventGeek. |

### Event Staff

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Staff](actions/list-event-staff.md) | read | Retrieves event staff records from EventGeek. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Field](actions/get-field.md) | read | Retrieves a custom field from EventGeek by ID. |
| [List Fields](actions/list-fields.md) | read | Retrieves custom field records from EventGeek. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves a team from EventGeek by ID. |
| [List Teams](actions/list-teams.md) | read | Retrieves team records from your EventGeek account. |

