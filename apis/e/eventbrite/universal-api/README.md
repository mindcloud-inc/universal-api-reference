# <img src="https://images.mindcloud.co/apps/icons/eventbrite_1772654187273.png" alt="Eventbrite logo" width="28" height="28"> Eventbrite: Universal API

Create events, manage attendees, orders, venues, and organizers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eventbrite/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eventbrite.com
- **Vendor API docs:** https://www.eventbrite.com/platform/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List My Organizations](actions/list-my-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/list-my-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Venue](actions/create-organization-venue.md) | create | Creates a new organization venue in Eventbrite. |
| [Get Venue](actions/get-venue.md) | read | Retrieves a venue from Eventbrite. |
| [List Organization Venues](actions/list-organization-venues.md) | read | Retrieves organization venues from Eventbrite. |
| [Update Venue](actions/update-venue.md) | update | Updates an existing venue in Eventbrite. |

### Attendees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attendee](actions/get-attendee.md) | read | Retrieves an attendee from Eventbrite. |
| [List Event Attendees](actions/list-event-attendees.md) | read | Retrieves event attendees from Eventbrite. |
| [List Organization Attendees](actions/list-organization-attendees.md) | read | Retrieves organization attendees from Eventbrite. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Events](actions/list-organization-events.md) | read | Retrieves organization events from Eventbrite. |
| [List Venue Events](actions/list-venue-events.md) | read | Retrieves venue events from Eventbrite. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Event](actions/copy-event.md) | create | Copies an event in Eventbrite. |
| [Create Organization Event](actions/create-organization-event.md) | create | Creates a new organization event in Eventbrite. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Eventbrite. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Eventbrite. |
| [List Organizer Events](actions/list-organizer-events.md) | read | Retrieves organizer events from Eventbrite. |
| [Publish Event](actions/publish-event.md) | update | Publishes an event in Eventbrite. |
| [Unpublish Event](actions/unpublish-event.md) | update | Unpublishes an event in Eventbrite. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Eventbrite. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Eventbrite. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Orders](actions/list-event-orders.md) | read | Retrieves event orders from Eventbrite. |
| [List Organization Orders](actions/list-organization-orders.md) | read | Retrieves organization orders from Eventbrite. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List My Organizations](actions/list-my-organizations.md) | read | Retrieves your organizations from Eventbrite. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Attendees Report](actions/get-organization-attendees-report.md) | read | Retrieves an organization attendees report from Eventbrite. |
| [Get Organization Sales Report](actions/get-organization-sales-report.md) | read | Retrieves an organization sales report from Eventbrite. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Ticket Class](actions/create-event-ticket-class.md) | create | Creates a new event ticket class in Eventbrite. |
| [List Event Ticket Classes](actions/list-event-ticket-classes.md) | read | Retrieves event ticket classes from Eventbrite. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Eventbrite. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Organizer](actions/create-organization-organizer.md) | create | Creates a new organization organizer in Eventbrite. |
| [Get Organizer](actions/get-organizer.md) | read | Retrieves an organizer from Eventbrite. |
| [List Organization Organizers](actions/list-organization-organizers.md) | read | Retrieves organization organizers from Eventbrite. |
| [Update Organizer](actions/update-organizer.md) | update | Updates an existing organizer in Eventbrite. |

