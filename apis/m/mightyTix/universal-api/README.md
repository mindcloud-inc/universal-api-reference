# <img src="https://images.mindcloud.co/apps/icons/1200x630wa_1775501121722.png" alt="Mighty Tix logo" width="28" height="28"> Mighty Tix: Universal API

Admin GraphQL wrapper for managing accounts, events, sessions, ticket types, venues, users, and orders in Mighty Tix.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mightyTix/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mightytix.com
- **Vendor API docs:** https://mightytix.com/docs/admin-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyTix/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details from Mighty Tix. |
| [Update Account](actions/update-account.md) | update | Updates account details in Mighty Tix. |

### Admin Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Admin Access Token](actions/get-admin-access-token.md) | read | Retrieves an admin access token from Mighty Tix. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Mighty Tix. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from Mighty Tix. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Mighty Tix. |
| [List Events](actions/list-events.md) | read | Retrieves events from Mighty Tix. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Mighty Tix. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Mighty Tix. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Mighty Tix. |
| [Resend Order](actions/resend-order.md) | update | Resends an order in Mighty Tix. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Add Session Ticket Types To Session](actions/add-session-ticket-types-to-session.md) | update | Adds session ticket types to a session in Mighty Tix. |
| [Create Or Update Session Ticket Types](actions/create-or-update-session-ticket-types.md) | update | Creates or updates session ticket types in Mighty Tix. |
| [Create Session](actions/create-session.md) | create | Creates a new session in Mighty Tix. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from Mighty Tix. |
| [Get Session](actions/get-session.md) | read | Retrieves a session from Mighty Tix. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from Mighty Tix. |
| [Remove Session Ticket Types From Session](actions/remove-session-ticket-types-from-session.md) | update | Removes session ticket types from a session in Mighty Tix. |
| [Set Session Ticket Types On Session](actions/set-session-ticket-types-on-session.md) | update | Sets session ticket types on a session in Mighty Tix. |
| [Update Session](actions/update-session.md) | update | Updates an existing session in Mighty Tix. |

### Session Ticket Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session Ticket Type](actions/create-session-ticket-type.md) | create | Creates a new session ticket type in Mighty Tix. |
| [Delete Session Ticket Type](actions/delete-session-ticket-type.md) | delete | Deletes an existing session ticket type from Mighty Tix. |
| [Get Session Ticket Type](actions/get-session-ticket-type.md) | read | Retrieves a session ticket type from Mighty Tix. |
| [List Session Ticket Types](actions/list-session-ticket-types.md) | read | Retrieves session ticket types from Mighty Tix. |
| [Update Session Ticket Type](actions/update-session-ticket-type.md) | update | Updates an existing session ticket type in Mighty Tix. |

### Ticket Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Type](actions/create-ticket-type.md) | create | Creates a new ticket type in Mighty Tix. |
| [Delete Ticket Type](actions/delete-ticket-type.md) | delete | Deletes an existing ticket type from Mighty Tix. |
| [Get Ticket Type](actions/get-ticket-type.md) | read | Retrieves a ticket type from Mighty Tix. |
| [List Ticket Types](actions/list-ticket-types.md) | read | Retrieves ticket types from Mighty Tix. |
| [Reorder Ticket Types](actions/reorder-ticket-types.md) | update | Reorders ticket types in Mighty Tix. |
| [Update Ticket Type](actions/update-ticket-type.md) | update | Updates an existing ticket type in Mighty Tix. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Mighty Tix. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Mighty Tix. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Mighty Tix. |
| [List Users](actions/list-users.md) | read | Retrieves users from Mighty Tix. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Mighty Tix. |

### Venue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Venue](actions/create-venue.md) | create | Creates a new venue in Mighty Tix. |
| [Delete Venue](actions/delete-venue.md) | delete | Deletes an existing venue from Mighty Tix. |
| [Get Venue](actions/get-venue.md) | read | Retrieves a venue from Mighty Tix. |
| [List Venues](actions/list-venues.md) | read | Retrieves venues from Mighty Tix. |
| [Update Venue](actions/update-venue.md) | update | Updates an existing venue in Mighty Tix. |

