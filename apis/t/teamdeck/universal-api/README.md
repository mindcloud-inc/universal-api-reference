# <img src="https://images.mindcloud.co/apps/icons/teamdesk-icon_1775769375264.png" alt="Teamdeck logo" width="28" height="28"> Teamdeck: Universal API

Manage resources, projects, bookings, time entries, and vacations

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teamdeck/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://teamdeck.io
- **Vendor API docs:** https://teamdeck.io/developers/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization](actions/get-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamdeck/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Teamdeck. |
| [Delete Booking](actions/delete-booking.md) | delete | Deletes an existing booking from Teamdeck. |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from your Teamdeck organization. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from your Teamdeck organization. |
| [Update Booking](actions/update-booking.md) | update | Updates an existing booking in Teamdeck. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves your organization details from Teamdeck. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Teamdeck. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from your Teamdeck organization. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from your Teamdeck organization. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Teamdeck. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Resource](actions/activate-resource.md) | update | Activates an existing resource in Teamdeck. |
| [Deactivate Resource](actions/deactivate-resource.md) | update | Deactivates an existing resource in Teamdeck. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from your Teamdeck organization. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from your Teamdeck organization. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in Teamdeck. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes an existing time entry from Teamdeck. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from your Teamdeck organization. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from your Teamdeck organization. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates an existing time entry in Teamdeck. |

### Vacation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vacation](actions/create-vacation.md) | create | Creates a new vacation in Teamdeck. |
| [Delete Vacation](actions/delete-vacation.md) | delete | Deletes an existing vacation from Teamdeck. |
| [Get Vacation](actions/get-vacation.md) | read | Retrieves a vacation from your Teamdeck organization. |
| [List Vacations](actions/list-vacations.md) | read | Retrieves vacations from your Teamdeck organization. |
| [Update Vacation](actions/update-vacation.md) | update | Updates an existing vacation in Teamdeck. |

