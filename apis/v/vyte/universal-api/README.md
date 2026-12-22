# <img src="https://images.mindcloud.co/apps/icons/images-16_1774902529669.jpeg" alt="Vyte logo" width="28" height="28"> Vyte: Universal API

Vyte is a scheduling and booking platform API for managing organizations, users, teams, availability, booking pages, events, and related scheduling resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vyte/latest
- **Category:** Productivity / Scheduling
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vyte.in
- **Vendor API docs:** https://developer.vyte.in/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vyte/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Available Slots](actions/list-team-available-slots.md) | read | Retrieves available team slots from Vyte. |
| [List Team Slot Days](actions/list-team-slot-days.md) | read | Retrieves team slot days from Vyte. |

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Availabilities](actions/delete-user-availabilities.md) | delete | Deletes a user's availabilities from Vyte. |
| [Retrieve User Availabilities](actions/retrieve-user-availabilities.md) | read | Retrieves a user's availabilities from Vyte. |
| [Set User Availabilities](actions/set-user-availabilities.md) | create | Sets a user's availabilities in Vyte. |
| [Update User Availabilities](actions/update-user-availabilities.md) | update | Updates a user's availabilities in Vyte. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Calendar](actions/delete-user-calendar.md) | delete | Deletes a user's calendar from Vyte. |
| [List User Calendars](actions/list-user-calendars.md) | read | Retrieves a user's calendars from Vyte. |
| [Update User Calendars](actions/update-user-calendars.md) | update | Updates a user's calendars in Vyte. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Book Event With Team Member](actions/book-event-with-team-member.md) | create | Books an event with a team member in Vyte. |
| [Cancel Event](actions/cancel-event.md) | update | Cancels an event in Vyte. |
| [Confirm Event](actions/confirm-event.md) | update | Confirms an event in Vyte. |
| [Create Event](actions/create-event.md) | create | Creates a new event in Vyte. |
| [List Events](actions/list-events.md) | read | Retrieves a list of events from Vyte. |
| [List Team Members' Events](actions/list-team-members-events.md) | read | Retrieves team members' events from Vyte. |
| [Retrieve Event](actions/retrieve-event.md) | read | Retrieves an event from Vyte. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Vyte. |

### Slot

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Slots](actions/list-available-slots.md) | read | Retrieves available slots from Vyte. |

### Slot Day

| Action | Operation | Description |
| --- | --- | --- |
| [List Slot Days](actions/list-slot-days.md) | read | Retrieves slot days from Vyte. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in Vyte. |
| [Delete Team](actions/delete-team.md) | delete | Deletes an existing team from Vyte. |
| [List Teams](actions/list-teams.md) | read | Retrieves a list of teams from Vyte. |
| [Retrieve Team](actions/retrieve-team.md) | read | Retrieves a team from Vyte. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in Vyte. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Vyte. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Vyte. |
| [Remove User From Organization](actions/remove-user-from-organization.md) | delete | Removes a user from an organization in Vyte. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from Vyte. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Vyte. |

