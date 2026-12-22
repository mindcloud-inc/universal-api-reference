# <img src="https://images.mindcloud.co/apps/icons/procore_1774285479669.png" alt="Procore logo" width="28" height="28"> Procore: Universal API

Manage construction projects, resources, and financials

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/procore/latest
- **Category:** Productivity / Project Management
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.procore.com
- **Vendor API docs:** https://developers.procore.com/reference/rest/docs/rest-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/procore/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Budget

| Action | Operation | Description |
| --- | --- | --- |
| [Get Budget Metadata](actions/get-budget-metadata.md) | read | Retrieves budget metadata from Procore. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Procore. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Procore. |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in Procore. |
| [List Incidents](actions/list-incidents.md) | read | Retrieves incidents from Procore. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action Plan](actions/create-action-plan.md) | create | Creates a new action plan in Procore. |
| [Create Change Event](actions/create-change-event.md) | create | Creates a new change event in Procore. |
| [List Action Plans](actions/list-action-plans.md) | read | Retrieves action plans from Procore. |
| [List Change Events](actions/list-change-events.md) | read | Retrieves change events from Procore. |
| [List Commitment Contracts](actions/list-commitment-contracts.md) | read | Retrieves commitment contracts from Procore. |
| [List Drawing Areas](actions/list-drawing-areas.md) | read | Retrieves drawing areas from Procore. |
| [List Drawings](actions/list-drawings.md) | read | Retrieves drawings from Procore. |
| [List Observations](actions/list-observations.md) | read | Retrieves observation items from Procore. |
| [List Project Documents](actions/list-project-documents.md) | read | Retrieves project folders and files from Procore. |
| [List Project Locations](actions/list-project-locations.md) | read | Retrieves project locations from Procore. |
| [List Schedule Activities](actions/list-schedule-activities.md) | read | Retrieves schedule activities from Procore. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Procore. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedule Metadata](actions/get-schedule-metadata.md) | read | Retrieves schedule metadata from Procore. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves schedules from Procore. |

### Timesheet

| Action | Operation | Description |
| --- | --- | --- |
| [List Timesheets](actions/list-timesheets.md) | read | Retrieves timesheets from Procore. |
| [Update Timesheet Status](actions/update-timesheet-status.md) | update | Updates a timesheet approval status in Procore. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves current user details from Procore. |
| [List Company Users](actions/list-company-users.md) | read | Retrieves company users from Procore. |
| [List Project Users](actions/list-project-users.md) | read | Retrieves project users from Procore. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [List Company Vendors](actions/list-company-vendors.md) | read | Retrieves company vendors from Procore. |
| [List Project Vendors](actions/list-project-vendors.md) | read | Retrieves project vendors from Procore. |

