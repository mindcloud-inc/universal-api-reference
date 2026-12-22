# <img src="https://images.mindcloud.co/apps/icons/calendly-icon_1772136126114.png" alt="Calendly logo" width="28" height="28"> Calendly: Universal API

Schedule meetings, share booking links, automate reminders, and route invitees.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/calendly/latest
- **Category:** Productivity / Scheduling
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.calendly.com/api-docs/4b402d5ab3edd-calendly-developer
- **Vendor API docs:** https://developer.calendly.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendly/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Type Available Times](actions/list-event-type-available-times.md) | read | Retrieves available times for a Calendly event type. |
| [List User Availability Schedules](actions/list-user-availability-schedules.md) | read | Retrieves user availability schedules from Calendly. |
| [List User Busy Times](actions/list-user-busy-times.md) | read | Retrieves user busy times from Calendly. |

### Event Invitee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Invitee](actions/create-event-invitee.md) | create | Creates an event invitee in Calendly. |

### Event Invitees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Invitee](actions/get-event-invitee.md) | read | Retrieves an invitee for a Calendly event. |
| [List Event Invitees](actions/list-event-invitees.md) | read | Retrieves invitees for a Calendly event. |

### Event Types

| Action | Operation | Description |
| --- | --- | --- |
| [Create One-Off Event Type](actions/create-one-off-event-type.md) | create | Creates a one-off event type in Calendly. |
| [Get Event Type](actions/get-event-type.md) | read | Retrieves an event type from Calendly. |
| [List Event Types](actions/list-event-types.md) | read | Retrieves event types from Calendly. |

### Invitee No Shows

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invitee No Show](actions/create-invitee-no-show.md) | create | Marks an invitee as a no-show in Calendly. |
| [Get Invitee No Show](actions/get-invitee-no-show.md) | read | Retrieves an invitee no-show from Calendly. |
| [Unmark Invitee No Show](actions/unmark-invitee-no-show.md) | delete | Removes a no-show mark from a Calendly invitee. |

### Organization Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Memberships](actions/list-organization-memberships.md) | read | Retrieves organization memberships from Calendly. |

### Routing Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Routing Form Submissions](actions/list-routing-form-submissions.md) | read | Retrieves routing form submissions from Calendly. |
| [Submit Routing Form](actions/submit-routing-form.md) | create | Submits a routing form in Calendly. |

### Routing Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Routing Form](actions/get-routing-form.md) | read | Retrieves a routing form from Calendly. |
| [List Routing Forms](actions/list-routing-forms.md) | read | Retrieves routing forms from Calendly. |

### Scheduled Events

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Event](actions/cancel-event.md) | create | Cancels a scheduled event in Calendly. |
| [Get Scheduled Event](actions/get-scheduled-event.md) | read | Retrieves a scheduled event from Calendly. |
| [List Scheduled Events](actions/list-scheduled-events.md) | read | Retrieves scheduled events from Calendly. |

### Scheduling Links

| Action | Operation | Description |
| --- | --- | --- |
| [Create Single-Use Scheduling Link](actions/create-single-use-scheduling-link.md) | create | Creates a single-use scheduling link in Calendly. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Calendly. |

### Webhook Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in Calendly. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from Calendly. |
| [Get Webhook Subscription](actions/get-webhook-subscription.md) | read | Retrieves a webhook subscription from Calendly. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from Calendly. |

