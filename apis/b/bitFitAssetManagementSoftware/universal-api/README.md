# <img src="https://images.mindcloud.co/apps/icons/bitfit-icon_1775660439542.png" alt="bitFit Asset Management Software logo" width="28" height="28"> bitFit Asset Management Software: Universal API

BitFit Asset Management Software integrates with the BitFit asset management API for assets, locations, users, service requests, attachments, widgets, and related inventory data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bitFitAssetManagementSoftware/latest
- **Category:** IT Operations / IT Service Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://assets.bitfit.com/
- **Vendor API docs:** https://assets.bitfit.com/setup/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assets](actions/list-assets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitFitAssetManagementSoftware/actions/list-assets/run" \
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

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Assets](actions/list-assets.md) | read |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset](actions/get-asset.md) | read |  |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment](actions/get-attachment.md) | read |  |
| [List Attachments](actions/list-attachments.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read |  |
| [List Companies](actions/list-companies.md) | read |  |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget](actions/get-widget.md) | read |  |
| [List Widgets](actions/list-widgets.md) | read |  |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Consumable](actions/get-consumable.md) | read |  |
| [List Consumables](actions/list-consumables.md) | read |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Get List](actions/get-list.md) | read |  |
| [List Lists](actions/list-lists.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Get Config](actions/get-config.md) | read |  |
| [List Configs](actions/list-configs.md) | read |  |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read |  |
| [List Pages](actions/list-pages.md) | read |  |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Role](actions/get-role.md) | read |  |
| [List Roles](actions/list-roles.md) | read |  |

### Service Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request](actions/get-request.md) | read |  |
| [List Requests](actions/list-requests.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Rule](actions/get-inventory-rule.md) | read |  |
| [Get Widget Config](actions/get-widget-config.md) | read |  |
| [List Inventory Rules](actions/list-inventory-rules.md) | read |  |
| [List Widget Configs](actions/list-widget-configs.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

