# <img src="https://images.mindcloud.co/apps/icons/resource-guru-icon_1775664881261.png" alt="Resource Guru logo" width="28" height="28"> Resource Guru: Universal API

Connect Resource Guru to read and manage accounts, resources, bookings, clients, projects, time off, timesheets, custom fields, reports, and webhooks through the official OAuth2 API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/resourceGuru/latest
- **Category:** Productivity / Scheduling
- **Actions:** 52
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://resourceguruapp.com
- **Vendor API docs:** https://resourceguruapp.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Resources](actions/list-resources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/list-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (52)

### Activity Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Types](actions/list-activity-types.md) | read | Retrieves activity types from Resource Guru. |

### Archived Client

| Action | Operation | Description |
| --- | --- | --- |
| [List Archived Clients](actions/list-archived-clients.md) | read | Retrieves archived clients from Resource Guru. |

### Archived Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Archived Projects](actions/list-archived-projects.md) | read | Retrieves archived projects from Resource Guru. |

### Archived Resource

| Action | Operation | Description |
| --- | --- | --- |
| [List Archived Resources](actions/list-archived-resources.md) | read | Retrieves archived resources from Resource Guru. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Resource Guru. |
| [Delete Booking](actions/delete-booking.md) | delete | Deletes an existing booking from Resource Guru. |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from Resource Guru. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from Resource Guru. |
| [Update Booking](actions/update-booking.md) | update | Updates an existing booking in Resource Guru. |

### Booking Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Activities](actions/list-booking-activities.md) | read | Retrieves activities for a booking from Resource Guru. |

### Booking Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Remind Booking](actions/remind-booking.md) | update | Sends a booking reminder in Resource Guru. |

### Booking Resolution

| Action | Operation | Description |
| --- | --- | --- |
| [Resolve Booking](actions/resolve-booking.md) | update | Resolves a booking in Resource Guru. |

### Booking Split

| Action | Operation | Description |
| --- | --- | --- |
| [Split Booking](actions/split-booking.md) | update | Splits a booking in Resource Guru. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Resource Guru. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Resource Guru. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Resource Guru. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Resource Guru. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Resource Guru. |

### Client Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Client Bookings](actions/list-client-bookings.md) | read | Retrieves bookings for a client from Resource Guru. |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Resource Guru. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Field](actions/create-custom-field.md) | create | Creates a new custom field in Resource Guru. |
| [Delete Custom Field](actions/delete-custom-field.md) | delete | Deletes an existing custom field from Resource Guru. |
| [Get Custom Field](actions/get-custom-field.md) | read | Retrieves a custom field from Resource Guru. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from Resource Guru. |
| [Update Custom Field](actions/update-custom-field.md) | update | Updates an existing custom field in Resource Guru. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Resource Guru. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Resource Guru. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Resource Guru. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Resource Guru. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Resource Guru. |

### Project Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Bookings](actions/list-project-bookings.md) | read | Retrieves bookings for a project from Resource Guru. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in Resource Guru. |
| [Delete Resource](actions/delete-resource.md) | delete | Deletes an existing resource from Resource Guru. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from Resource Guru. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from Resource Guru. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Resource Guru. |

### Resource Booking

| Action | Operation | Description |
| --- | --- | --- |
| [List Resource Bookings](actions/list-resource-bookings.md) | read | Retrieves bookings for a resource from Resource Guru. |

### Resource Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Resource](actions/invite-resource.md) | update | Invites a resource in Resource Guru. |

### Resource Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Type](actions/get-resource-type.md) | read | Retrieves a resource type from Resource Guru. |
| [List Resource Types](actions/list-resource-types.md) | read | Retrieves resource types from Resource Guru. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Timesheet](actions/create-timesheet.md) | create | Creates a new timesheet in Resource Guru. |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves timesheets from Resource Guru. |
| [Update Timesheet](actions/update-timesheet.md) | update | Updates an existing timesheet in Resource Guru. |

### Timesheet Dismissal

| Action | Operation | Description |
| --- | --- | --- |
| [Dismiss Timesheet](actions/dismiss-timesheet.md) | update | Dismisses a timesheet in Resource Guru. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Resource Guru. |
| [List Users](actions/list-users.md) | read | Retrieves users from Resource Guru. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Resource Guru. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Resource Guru. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Resource Guru. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Resource Guru. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Resource Guru. |

### Webhook Test

| Action | Operation | Description |
| --- | --- | --- |
| [Test Webhook](actions/test-webhook.md) | update | Tests a webhook in Resource Guru. |

