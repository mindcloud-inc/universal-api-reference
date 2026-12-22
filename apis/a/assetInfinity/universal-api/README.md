# <img src="https://images.mindcloud.co/apps/icons/asset-infinity_1775493253588.png" alt="Asset Infinity logo" width="28" height="28"> Asset Infinity: Universal API

Asset Infinity is an asset management platform for tracking assets, inventory, locations, departments, vendors, tickets, and related operational metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/assetInfinity/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.assetinfinity.com
- **Vendor API docs:** https://api.assetinfinity.io/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Session](actions/get-current-session.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/get-current-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset Dropdown](actions/get-asset-dropdown.md) | read | Retrieves asset dropdown options from Asset Infinity. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from Asset Infinity. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Asset Infinity. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Departments By User](actions/get-departments-by-user.md) | read | Retrieves departments for a user in Asset Infinity. |
| [List Departments](actions/list-departments.md) | read | Retrieves departments from Asset Infinity. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Items](actions/get-items.md) | read | Retrieves items from Asset Infinity. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from Asset Infinity. |
| [List Models](actions/list-models.md) | read | Retrieves models from Asset Infinity. |
| [List Parts](actions/list-parts.md) | read | Retrieves parts from Asset Infinity. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Locations](actions/get-ticket-locations.md) | read | Retrieves ticket locations from Asset Infinity. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from Asset Infinity. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List App Roles](actions/list-app-roles.md) | read | Retrieves app roles from Asset Infinity. |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from Asset Infinity. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Status Types](actions/list-status-types.md) | read | Retrieves status types from Asset Infinity. |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from Asset Infinity. |

### Stock Movements

| Action | Operation | Description |
| --- | --- | --- |
| [List Movement Type Statuses](actions/list-movement-type-statuses.md) | read | Retrieves movement type statuses from Asset Infinity. |
| [List Movement Types](actions/list-movement-types.md) | read | Retrieves movement types from Asset Infinity. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Groups](actions/get-user-groups.md) | read | Retrieves user groups from Asset Infinity. |
| [List User Group Grid](actions/list-user-group-grid.md) | read | Retrieves user groups for the Asset Infinity grid. |
| [List User Group Types](actions/list-user-group-types.md) | read | Retrieves user group types from Asset Infinity. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ticket Details](actions/get-ticket-details.md) | read | Retrieves ticket details from Asset Infinity. |
| [Get Ticket Groups](actions/get-ticket-groups.md) | read | Retrieves ticket groups from Asset Infinity. |
| [Get Ticket Priorities](actions/get-ticket-priorities.md) | read | Retrieves ticket priorities from Asset Infinity. |
| [Get Ticket Statuses](actions/get-ticket-statuses.md) | read | Retrieves ticket statuses from Asset Infinity. |
| [Get Ticket Type Dropdown](actions/get-ticket-type-dropdown.md) | read | Retrieves ticket type dropdown options from Asset Infinity. |
| [List Request Types](actions/list-request-types.md) | read | Retrieves request types from Asset Infinity. |
| [List Requests](actions/list-requests.md) | read | Retrieves requests from Asset Infinity. |
| [List Ticket Type Grid](actions/list-ticket-type-grid.md) | read | Retrieves ticket types for the Asset Infinity grid. |
| [List Ticket Types](actions/list-ticket-types.md) | read | Retrieves ticket types from Asset Infinity. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unit Master](actions/get-unit-master.md) | read | Retrieves unit master records from Asset Infinity. |
| [List Conditions](actions/list-conditions.md) | read | Retrieves conditions from Asset Infinity. |
| [List Reason Dropdown](actions/list-reason-dropdown.md) | read | Retrieves reason dropdown options from Asset Infinity. |
| [List Reasons](actions/list-reasons.md) | read | Retrieves reasons from Asset Infinity. |
| [List Tax Groups](actions/list-tax-groups.md) | read | Retrieves tax groups from Asset Infinity. |
| [List Tax Settings](actions/list-tax-settings.md) | read | Retrieves tax settings from Asset Infinity. |
| [List Units](actions/list-units.md) | read | Retrieves units from Asset Infinity. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Session](actions/get-current-session.md) | read | Retrieves current session details from Asset Infinity. |
| [Get Ticket Group Assignees](actions/get-ticket-group-assignees.md) | read | Retrieves ticket group assignees from Asset Infinity. |
| [List Users](actions/list-users.md) | read | Retrieves users from Asset Infinity. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendors](actions/get-vendors.md) | read | Retrieves vendors from Asset Infinity. |
| [List Vendors and Customers](actions/list-vendors-and-customers.md) | read | Retrieves vendors and customers from Asset Infinity. |

