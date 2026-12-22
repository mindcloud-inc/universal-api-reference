# <img src="https://images.mindcloud.co/apps/icons/hub-planner_1776722887971.png" alt="Hub Planner logo" width="28" height="28"> Hub Planner: Universal API

Hub Planner, now part of Milient Resource Management, provides resource planning, project scheduling, bookings, timesheets, vacations, groups, clients, and related resource management data through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hubPlanner/latest
- **Category:** Productivity / Scheduling
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hubplanner.com
- **Vendor API docs:** https://github.com/hubplanner/API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubPlanner/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Booking Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Category](actions/get-booking-category.md) | read | Retrieves a booking category from Hub Planner. |
| [List Booking Categories](actions/list-booking-categories.md) | read | Retrieves booking categories from Hub Planner. |
| [Search Booking Categories](actions/search-booking-categories.md) | read | Finds booking categories in Hub Planner by search criteria. |

### Calendar Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from Hub Planner. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from Hub Planner. |
| [Search Bookings](actions/search-bookings.md) | read | Finds bookings in Hub Planner by search criteria. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Hub Planner. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Hub Planner. |
| [Search Clients](actions/search-clients.md) | read | Finds clients in Hub Planner by search criteria. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Hub Planner. |
| [List Events](actions/list-events.md) | read | Retrieves events from Hub Planner. |
| [Search Events](actions/search-events.md) | read | Finds events in Hub Planner by search criteria. |

### Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [Get Holiday](actions/get-holiday.md) | read | Retrieves a holiday from Hub Planner. |
| [List Holidays](actions/list-holidays.md) | read | Retrieves holidays from Hub Planner. |
| [Search Holidays](actions/search-holidays.md) | read | Finds holidays in Hub Planner by search criteria. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Rate](actions/get-billing-rate.md) | read | Retrieves a billing rate from Hub Planner. |
| [List Billing Rates](actions/list-billing-rates.md) | read | Retrieves billing rates from Hub Planner. |
| [Search Billing Rates](actions/search-billing-rates.md) | read | Finds billing rates in Hub Planner by search criteria. |

### Project Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Group](actions/get-project-group.md) | read | Retrieves a project group from Hub Planner. |
| [List Project Groups](actions/list-project-groups.md) | read | Retrieves project groups from Hub Planner. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Hub Planner. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Hub Planner. |
| [Search Projects](actions/search-projects.md) | read | Finds projects in Hub Planner by search criteria. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from Hub Planner. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from Hub Planner. |
| [Search Resources](actions/search-resources.md) | read | Finds resources in Hub Planner by search criteria. |

### Resource Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Resource Groups](actions/list-resource-groups.md) | read | Retrieves resource groups from Hub Planner. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Hub Planner. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves time entries from Hub Planner. |
| [Search Time Entries](actions/search-time-entries.md) | read | Finds time entries in Hub Planner by search criteria. |

