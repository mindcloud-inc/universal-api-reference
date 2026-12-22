# <img src="https://images.mindcloud.co/apps/icons/billetweb_1773851131572.png" alt="Billetweb logo" width="28" height="28"> Billetweb: Universal API

Manage events, ticket sales, attendees, and payouts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billetweb/latest
- **Category:** Support / Ticketing
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.billetweb.fr
- **Vendor API docs:** https://www.billetweb.fr/bo/api.php

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billetweb/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Accounting Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounting Entries](actions/list-accounting-entries.md) | read | Retrieves accounting entries from your Billetweb account. |

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [List All Attendees](actions/list-all-attendees.md) | read | Retrieves attendees across all Billetweb events. |
| [List Event Attendees](actions/list-event-attendees.md) | read | Retrieves attendees for a Billetweb event. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Content](actions/get-campaign-content.md) | read | Retrieves campaign content from your Billetweb account. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from your Billetweb account. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List CRM Contacts](actions/list-crm-contacts.md) | read | Retrieves CRM contacts from your Billetweb account. |

### Date Change

| Action | Operation | Description |
| --- | --- | --- |
| [List Session Changes](actions/list-session-changes.md) | read | Retrieves session changes from your Billetweb account. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from your Billetweb account. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event From Template](actions/create-event-from-template.md) | create | Creates a new event in Billetweb from a template. |
| [List Event Availability](actions/list-event-availability.md) | read | Retrieves availability for a Billetweb event. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Forms](actions/list-shared-forms.md) | read | Retrieves shared forms from your Billetweb account. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Add List Entry](actions/add-list-entry.md) | create | Adds an entry to a Billetweb list. |
| [Get List Content](actions/get-list-content.md) | read | Retrieves the contents of a Billetweb list. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from your Billetweb account. |
| [Replace List Contents](actions/replace-list-contents.md) | update | Replaces the contents of a Billetweb list. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Add Offline Order](actions/add-offline-order.md) | create | Creates a new offline order in Billetweb. |

### Payout

| Action | Operation | Description |
| --- | --- | --- |
| [List Payouts](actions/list-payouts.md) | read | Retrieves payouts from your Billetweb account. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List CRM Segments](actions/list-crm-segments.md) | read | Retrieves CRM segments from your Billetweb account. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Event Sessions](actions/create-or-update-event-sessions.md) | update | Creates or updates event sessions in Billetweb. |
| [List Event Sessions](actions/list-event-sessions.md) | read | Retrieves sessions for a Billetweb event. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Waiting List](actions/list-event-waiting-list.md) | read | Retrieves the waiting list for a Billetweb event. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Event Tickets](actions/create-or-update-event-tickets.md) | update | Creates or updates event tickets in Billetweb. |
| [List Event Tickets](actions/list-event-tickets.md) | read | Retrieves tickets for a Billetweb event. |

