# <img src="https://images.mindcloud.co/apps/icons/7-time_1775589174468.png" alt="Seven Time logo" width="28" height="28"> Seven Time: Universal API

Manage projects, work orders, time logs, and customers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sevenTime/latest
- **Category:** Support / Field Service
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://seventime.se
- **Vendor API docs:** https://docs.seventime.se

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from a Seven Time workspace. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read | Retrieves departments from a Seven Time workspace. |

### Invoice Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoice Tags](actions/list-invoice-tags.md) | read | Retrieves invoice tags from Seven Time. |

### Machine Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Machine Types](actions/list-machine-types.md) | read | Retrieves machine types from Seven Time. |

### Price List

| Action | Operation | Description |
| --- | --- | --- |
| [List Price Lists](actions/list-price-lists.md) | read | Retrieves price lists from Seven Time. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from a Seven Time workspace. |

### Project Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Statuses](actions/list-project-statuses.md) | read | Retrieves project statuses from Seven Time. |

### Project Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Tags](actions/list-project-tags.md) | read | Retrieves project tags from Seven Time. |

### Project Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Types](actions/list-project-types.md) | read | Retrieves project types from Seven Time. |

### Quote Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Quote Categories](actions/list-quote-categories.md) | read | Retrieves quote categories from Seven Time. |

### Quote Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Quote Templates](actions/list-quote-templates.md) | read | Retrieves quote templates from Seven Time. |

### Result Unit

| Action | Operation | Description |
| --- | --- | --- |
| [List Result Units](actions/list-result-units.md) | read | Retrieves result units from Seven Time. |

### Time Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Categories](actions/list-time-categories.md) | read | Retrieves time categories from Seven Time. |

### Time Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Logs](actions/list-time-logs.md) | read | Retrieves time logs from a Seven Time workspace. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from a Seven Time workspace. |
| [List Users](actions/list-users.md) | read | Retrieves users from a Seven Time workspace. |

### User Role

| Action | Operation | Description |
| --- | --- | --- |
| [List User Roles](actions/list-user-roles.md) | read | Retrieves user roles from Seven Time. |

### User Salary Type

| Action | Operation | Description |
| --- | --- | --- |
| [List User Salary Types](actions/list-user-salary-types.md) | read | Retrieves user salary types from Seven Time. |

### User Skill

| Action | Operation | Description |
| --- | --- | --- |
| [List User Skills](actions/list-user-skills.md) | read | Retrieves user skills from Seven Time. |

### User Work Type

| Action | Operation | Description |
| --- | --- | --- |
| [List User Work Types](actions/list-user-work-types.md) | read | Retrieves user work types from Seven Time. |

### Work Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Order Statuses](actions/list-work-order-statuses.md) | read | Retrieves work order statuses from Seven Time. |

### Work Order Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Order Tags](actions/list-work-order-tags.md) | read | Retrieves work order tags from Seven Time. |

### Work Order Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Order Types](actions/list-work-order-types.md) | read | Retrieves work order types from Seven Time. |

### Work Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Schedules](actions/list-work-schedules.md) | read | Retrieves work schedules from Seven Time. |

