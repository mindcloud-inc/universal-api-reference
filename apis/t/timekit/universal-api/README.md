# <img src="https://images.mindcloud.co/apps/icons/timekit_1774366632157.png" alt="Timekit logo" width="28" height="28"> Timekit: Universal API

Empower your customers to book your team and grow your business with automated scheduling.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timekit/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.timekit.io/
- **Vendor API docs:** https://developers.timekit.io/reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current App](actions/get-current-app.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timekit/actions/get-current-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current App](actions/get-current-app.md) | read | Retrieves the current app from Timekit. |

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability Counts](actions/get-availability-counts.md) | read | Retrieves available timeslot counts from Timekit. |
| [Get Availability Dates](actions/get-availability-dates.md) | read | Retrieves available booking dates from Timekit. |
| [Get Unavailable Slots](actions/get-unavailable-slots.md) | read | Retrieves unavailable booking timeslots from Timekit. |
| [Query Availability](actions/query-availability.md) | read | Finds available booking timeslots in Timekit. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Timekit. |
| [Delete Booking](actions/delete-booking.md) | delete | Deletes an existing booking from Timekit. |
| [Get Booking](actions/get-booking.md) | read | Retrieves details for a booking from Timekit. |
| [List Bookings](actions/list-bookings.md) | read | Lists all existing bookings in Timekit. |
| [Reschedule Booking](actions/reschedule-booking.md) | update |  |
| [Update Booking Meta](actions/update-booking-meta.md) | update | Updates metadata for a booking in Timekit. |
| [Update Booking State](actions/update-booking-state.md) | update | Updates a booking's state in Timekit. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Lists all available locations in Timekit. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Resource](actions/add-project-resource.md) | update | Adds a resource to a project in Timekit. |
| [Create Project](actions/create-project.md) | create | Creates a new project in Timekit. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Timekit. |
| [List Project Resources](actions/list-project-resources.md) | read | Lists resources for a project in Timekit. |
| [List Projects](actions/list-projects.md) | read | Lists all scheduling projects in Timekit. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Timekit. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in Timekit. |
| [Delete Resource](actions/delete-resource.md) | delete | Deletes an existing resource from Timekit. |
| [Get Resource](actions/get-resource.md) | read | Retrieves details for a resource from Timekit. |
| [List Resources](actions/list-resources.md) | read | Lists all available resources in Timekit. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Timekit. |

