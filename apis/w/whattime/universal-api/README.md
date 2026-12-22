# <img src="https://images.mindcloud.co/apps/icons/whattime_1774277884194.png" alt="Whattime logo" width="28" height="28"> Whattime: Universal API

Manage bookings, calendars, availability, routing forms, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whattime/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://whattime.co.kr
- **Vendor API docs:** https://developer.whattime.co.kr/swagger

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My User](actions/get-my-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whattime/actions/get-my-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Create Availability](actions/create-availability.md) | create |  |
| [Delete Availability](actions/delete-availability.md) | delete |  |
| [Get Availability](actions/get-availability.md) | read |  |
| [Get Basic Availability](actions/get-basic-availability.md) | read |  |
| [List Availabilities](actions/list-availabilities.md) | read |  |
| [Update Availability](actions/update-availability.md) | update |  |
| [Update Basic Availability](actions/update-basic-availability.md) | update |  |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar](actions/get-calendar.md) | read |  |
| [List Calendars](actions/list-calendars.md) | read |  |
| [Upsert Calendar](actions/upsert-calendar.md) | update |  |

### Calendar Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar Connection](actions/create-calendar-connection.md) | create |  |
| [Delete Calendar Connection](actions/delete-calendar-connection.md) | delete |  |
| [Get Calendar Connection](actions/get-calendar-connection.md) | read |  |
| [List Calendar Connections](actions/list-calendar-connections.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Organization](actions/get-current-organization.md) | read |  |

### Organization Member

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Organization Member](actions/delete-organization-member.md) | delete |  |
| [Get Organization Member](actions/get-organization-member.md) | read |  |
| [Invite Organization Member](actions/invite-organization-member.md) | create |  |
| [List Organization Members](actions/list-organization-members.md) | read |  |
| [Update Organization Member](actions/update-organization-member.md) | update |  |

### Reservation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reservation](actions/get-reservation.md) | read |  |
| [List Reservations](actions/list-reservations.md) | read |  |

### Routing Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Routing Form](actions/create-routing-form.md) | create |  |
| [Get Routing Form](actions/get-routing-form.md) | read |  |
| [List Routing Forms](actions/list-routing-forms.md) | read |  |
| [Update Routing Form](actions/update-routing-form.md) | update |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Schedule](actions/cancel-schedule.md) | update |  |
| [Create Schedule](actions/create-schedule.md) | create |  |
| [Get Schedule](actions/get-schedule.md) | read |  |
| [List Recent Schedules](actions/list-recent-schedules.md) | read |  |
| [Reschedule Schedule](actions/reschedule-schedule.md) | update |  |

### Slot

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendar Slots](actions/list-calendar-slots.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create |  |
| [Get Current Auth User](actions/get-current-auth-user.md) | read |  |
| [Get My User](actions/get-my-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

