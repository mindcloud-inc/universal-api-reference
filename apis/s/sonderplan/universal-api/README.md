# <img src="https://images.mindcloud.co/apps/icons/sonderplan-icon_1776107535841.png" alt="Sonderplan logo" width="28" height="28"> Sonderplan: Universal API

Sonderplan is an online resource scheduling platform for managing rooms, equipment, people, projects, quotes, invoices, and time tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sonderplan/latest
- **Category:** Productivity / Scheduling
- **Actions:** 51
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sonderplan.com
- **Vendor API docs:** https://docs.sonderplan.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Instance](actions/get-instance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-instance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (51)

### Billable Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Billable Item](actions/create-billable-item.md) | create |  |
| [Delete Billable Item](actions/delete-billable-item.md) | delete |  |
| [Get Billable Items](actions/get-billable-items.md) | read |  |
| [Update Billable Item](actions/update-billable-item.md) | update |  |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create |  |
| [Delete Booking](actions/delete-booking.md) | delete |  |
| [Get Bookings](actions/get-bookings.md) | read |  |
| [Lock Booking](actions/lock-booking.md) | update |  |
| [Unlock Booking](actions/unlock-booking.md) | update |  |
| [Update Booking](actions/update-booking.md) | update |  |

### Booking Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Bookings](actions/bulk-bookings.md) | create |  |

### Booking Clash

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Clashes](actions/get-booking-clashes.md) | read |  |

### Calendar Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar Subscription](actions/create-calendar-subscription.md) | create |  |
| [Delete Calendar Subscription](actions/delete-calendar-subscription.md) | delete |  |
| [Get Calendar Subscriptions](actions/get-calendar-subscriptions.md) | read |  |
| [Update Calendar Subscription](actions/update-calendar-subscription.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Delete Contact](actions/delete-contact.md) | delete |  |
| [Get Contacts](actions/get-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create |  |
| [Delete Custom Field](actions/delete-custom-field.md) | delete |  |
| [Get Custom Fields](actions/get-custom-fields.md) | read |  |
| [Update Custom Field](actions/update-custom-field.md) | update |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [Get Groups](actions/get-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Instance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instance](actions/get-instance.md) | read |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate Invoice](actions/duplicate-invoice.md) | create |  |
| [Get Invoices](actions/get-invoices.md) | read |  |

### Invoice Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Invoice PDF](actions/generate-invoice-pdf.md) | read |  |

### Invoice Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice Template](actions/create-invoice-template.md) | create |  |
| [Delete Invoice Template](actions/delete-invoice-template.md) | delete |  |
| [Get Invoice Templates](actions/get-invoice-templates.md) | read |  |
| [Update Invoice Template](actions/update-invoice-template.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Projects](actions/get-projects.md) | read |  |

### Project Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Folders](actions/get-project-folders.md) | read |  |

### Project Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Phases](actions/get-project-phases.md) | read |  |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate Quote](actions/duplicate-quote.md) | create |  |
| [Get Quotes](actions/get-quotes.md) | read |  |

### Quote Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Quote PDF](actions/generate-quote-pdf.md) | read |  |

### Rate Scheme

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rate Schemes](actions/get-rate-schemes.md) | read |  |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resources](actions/get-resources.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status](actions/get-status.md) | read |  |

### Tax

| Action | Operation | Description |
| --- | --- | --- |
| [Get Taxes](actions/get-taxes.md) | read |  |

### Time Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Activities](actions/get-time-activities.md) | read |  |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Entries](actions/get-time-entries.md) | read |  |
| [Stop Time Entry](actions/stop-time-entry.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspaces](actions/get-workspaces.md) | read |  |

