# <img src="https://images.mindcloud.co/apps/icons/billetto_1776861150180.png" alt="Billetto logo" width="28" height="28"> Billetto: Universal API

Billetto is an event ticketing platform for organizers, audiences, public event discovery, reporting, webhooks, and target group management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billetto/latest
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://billetto.dk
- **Vendor API docs:** https://api.billetto.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Public Events](actions/list-public-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billetto/actions/list-public-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [List Attendees](actions/list-attendees.md) | read | Retrieves attendees from Billetto. |
| [List Event Attendees](actions/list-event-attendees.md) | read | Retrieves attendees for an event from Billetto. |
| [Retrieve Attendee](actions/retrieve-attendee.md) | read | Retrieves an attendee from Billetto. |

### Business Intelligence Report

| Action | Operation | Description |
| --- | --- | --- |
| [Email BI Report](actions/email-bi-report.md) | create | Sends a business intelligence report from Billetto by email. |
| [Retrieve BI Report](actions/retrieve-bi-report.md) | read | Retrieves a business intelligence report from Billetto in JSON. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Billetto. |
| [List Event Campaigns](actions/list-event-campaigns.md) | read | Retrieves campaigns for an event from Billetto. |
| [Retrieve Campaign](actions/retrieve-campaign.md) | read | Retrieves a campaign from Billetto. |
| [Retrieve Event Campaign](actions/retrieve-event-campaign.md) | read | Retrieves an event campaign from Billetto. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from Billetto. |
| [Retrieve Event](actions/retrieve-event.md) | read | Retrieves an event from Billetto. |

### Ledger Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Ledger Entries](actions/list-ledger-entries.md) | read | Retrieves ledger entries from Billetto. |
| [Retrieve Ledger Entry](actions/retrieve-ledger-entry.md) | read | Retrieves a ledger entry from Billetto. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Billetto. |
| [Retrieve Order](actions/retrieve-order.md) | read | Retrieves an order from Billetto. |

### Public Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Events](actions/list-public-events.md) | read | Retrieves public events from Billetto. |
| [Retrieve Public Event](actions/retrieve-public-event.md) | read | Retrieves a public event from Billetto. |

### Target Group

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Target Group](actions/delete-target-group.md) | delete | Deletes a target group from Billetto. |
| [List Target Groups](actions/list-target-groups.md) | read | Retrieves target groups from Billetto. |
| [Retrieve Target Group](actions/retrieve-target-group.md) | read | Retrieves a target group from Billetto. |

### Target Group Import

| Action | Operation | Description |
| --- | --- | --- |
| [Create Target Group Import](actions/create-target-group-import.md) | create | Creates a target group import in Billetto. |
| [List Target Group Imports](actions/list-target-group-imports.md) | read | Retrieves imports for a target group from Billetto. |
| [List Target Group Imports By Target Group](actions/list-target-group-imports-by-target-group.md) | read | Retrieves target group imports from Billetto by target group. |

### Target Group Import Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Import Members](actions/list-target-group-import-members.md) | read | Retrieves target group import members from Billetto. |

### Target Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Target Group Member](actions/create-target-group-member.md) | create | Creates a target group member in Billetto. |
| [Delete Target Group Member](actions/delete-target-group-member.md) | delete | Deletes a target group member from Billetto. |
| [List Target Group Members](actions/list-target-group-members.md) | read | Retrieves target group members from Billetto. |
| [Update Target Group Member](actions/update-target-group-member.md) | update | Updates a target group member in Billetto. |

### Ticket Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticket Types](actions/list-ticket-types.md) | read | Retrieves ticket types from Billetto. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Billetto. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Billetto. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Billetto. |
| [Retrieve Webhook](actions/retrieve-webhook.md) | read | Retrieves a webhook from Billetto. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in Billetto. |

### Webhook Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Webhook Secret](actions/generate-webhook-secret.md) | create | Creates a webhook secret in Billetto. |
| [Revoke Webhook Secret](actions/revoke-webhook-secret.md) | delete | Deletes a webhook secret from Billetto. |

