# <img src="https://images.mindcloud.co/apps/icons/images-1_1773330398344.png" alt="HappyFox logo" width="28" height="28"> HappyFox: Universal API

HappyFox: Manage support tickets, contacts, contact groups, and help desk metadata across tenant-specific HappyFox domains.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/happyFox/latest
- **Category:** Support / Ticketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.happyfox.com/
- **Vendor API docs:** https://support.happyfox.com/kb/article/360-api-for-happyfox/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tickets](actions/list-tickets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyFox/actions/list-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from HappyFox. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in HappyFox. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from HappyFox. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from HappyFox. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in HappyFox. |

### Contact Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Contact Custom Fields](actions/list-contact-custom-fields.md) | read | Retrieves contact custom fields from HappyFox. |

### Contact Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Group](actions/create-contact-group.md) | create | Creates a new contact group in HappyFox. |
| [List Contact Groups](actions/list-contact-groups.md) | read | Retrieves contact groups from HappyFox. |
| [Remove Contacts from Contact Group](actions/remove-contacts-from-contact-group.md) | update | Removes contacts from a HappyFox contact group. |
| [Update Contact Group](actions/update-contact-group.md) | update | Updates an existing contact group in HappyFox. |
| [Update Contact Group Members](actions/update-contact-group-members.md) | update | Updates contacts in a HappyFox contact group. |

### Priority

| Action | Operation | Description |
| --- | --- | --- |
| [List Priorities](actions/list-priorities.md) | read | Retrieves priorities from HappyFox. |

### Staff

| Action | Operation | Description |
| --- | --- | --- |
| [List Staff](actions/list-staff.md) | read | Retrieves staff members from HappyFox. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from HappyFox. |

### Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Add Staff Private Note](actions/add-staff-private-note.md) | create | Adds a private note to a ticket in HappyFox. |
| [Add Staff Update](actions/add-staff-update.md) | create | Adds a staff update to a ticket in HappyFox. |
| [Create Ticket](actions/create-ticket.md) | create | Creates a new ticket in HappyFox. |
| [Get Ticket](actions/get-ticket.md) | read | Retrieves a ticket from HappyFox. |
| [List Tickets](actions/list-tickets.md) | read | Retrieves tickets from HappyFox. |
| [Move Ticket](actions/move-ticket.md) | update | Moves a ticket to another category in HappyFox. |
| [Update Ticket Custom Fields](actions/update-ticket-custom-fields.md) | update | Updates a ticket's custom fields in HappyFox. |
| [Update Ticket Properties](actions/update-ticket-properties.md) | update | Updates ticket properties in HappyFox. |
| [Update Ticket Tags](actions/update-ticket-tags.md) | update | Updates a ticket's tags in HappyFox. |

### Ticket Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Custom Fields](actions/list-ticket-custom-fields.md) | read | Retrieves ticket custom fields from HappyFox. |

