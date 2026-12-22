# <img src="https://images.mindcloud.co/apps/icons/favicon_1775482764551.png" alt="ApptiveGrid logo" width="28" height="28"> ApptiveGrid: Universal API

Build, manage, and automate structured business data in ApptiveGrid.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/apptiveGrid/latest
- **Category:** IT Operations / Database
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.apptivegrid.de/
- **Vendor API docs:** https://pub.dev/documentation/apptive_grid_core/latest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apptiveGrid/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Access Credential

| Action | Operation | Description |
| --- | --- | --- |
| [List Access Credentials](actions/list-access-credentials.md) | read | Retrieves access credentials from ApptiveGrid. |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from ApptiveGrid. |

### Flow

| Action | Operation | Description |
| --- | --- | --- |
| [List Flows](actions/list-flows.md) | read | Retrieves flows from ApptiveGrid. |
| [List Space Flows](actions/list-space-flows.md) | read | Retrieves flows from an ApptiveGrid space. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Grid Forms](actions/list-grid-forms.md) | read | Retrieves forms from an ApptiveGrid grid. |

### Grid

| Action | Operation | Description |
| --- | --- | --- |
| [Create Grid](actions/create-grid.md) | create | Creates a new grid in ApptiveGrid. |
| [Delete Grid](actions/delete-grid.md) | delete | Deletes an existing grid from ApptiveGrid. |
| [Get Grid Details](actions/get-grid-details.md) | read | Retrieves a grid from ApptiveGrid. |
| [List Space Grids](actions/list-space-grids.md) | read | Retrieves grids from an ApptiveGrid space. |

### Grid Row

| Action | Operation | Description |
| --- | --- | --- |
| [List Grid Rows](actions/list-grid-rows.md) | read | Retrieves grid rows from ApptiveGrid. |

### Grid Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Get Grid Schema](actions/get-grid-schema.md) | read | Retrieves a grid schema from ApptiveGrid. |

### Hook

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Hooks](actions/list-space-hooks.md) | read | Retrieves hooks from an ApptiveGrid space. |

### Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Invitations](actions/list-space-invitations.md) | read | Retrieves invitations from an ApptiveGrid space. |

### Share

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Shares](actions/list-space-shares.md) | read | Retrieves shares from an ApptiveGrid space. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create | Creates a new space in ApptiveGrid. |
| [Delete Space](actions/delete-space.md) | delete | Deletes an existing space from ApptiveGrid. |
| [Get Space Details](actions/get-space-details.md) | read | Retrieves a space from ApptiveGrid. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from ApptiveGrid. |

### Stateful View

| Action | Operation | Description |
| --- | --- | --- |
| [List Grid Stateful Views](actions/list-grid-stateful-views.md) | read | Retrieves stateful views from an ApptiveGrid grid. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves a user from ApptiveGrid. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [List Grid Views](actions/list-grid-views.md) | read | Retrieves views from an ApptiveGrid grid. |

### Virtual Grid

| Action | Operation | Description |
| --- | --- | --- |
| [List Grid Virtual Grids](actions/list-grid-virtual-grids.md) | read | Retrieves virtual grids from an ApptiveGrid grid. |

