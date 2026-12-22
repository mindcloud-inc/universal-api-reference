# <img src="https://images.mindcloud.co/apps/icons/image-09b86b2bf0_1776104805195.png" alt="Vacation Tracker logo" width="28" height="28"> Vacation Tracker: Universal API

Manage PTO users, leaves, locations, and leave types

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vacationTracker/latest
- **Category:** Human Resources / HRIS
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vacationtracker.io
- **Vendor API docs:** https://vacationtracker.io/developers/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Departments](actions/list-departments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vacationTracker/actions/list-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read |  |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [List Leave Types](actions/list-leave-types.md) | read |  |
| [List Leaves](actions/list-leaves.md) | read |  |

