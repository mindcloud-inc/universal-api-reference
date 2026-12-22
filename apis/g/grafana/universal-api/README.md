# <img src="https://images.mindcloud.co/apps/icons/clip-path-group-3_1781897072793.png" alt="Grafana logo" width="28" height="28"> Grafana: Universal API

Create and inspect Grafana Cloud resources through the Grafana HTTP API using a service account token.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/grafana/latest
- **Category:** IT Operations / Observability
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://grafana.com
- **Vendor API docs:** https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (46)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Export Alert Rule](actions/export-alert-rule.md) | read | Exports an alert rule from Grafana. |
| [Export Alert Rule Group](actions/export-alert-rule-group.md) | read | Exports an alert rule group from Grafana. |
| [Export All Alert Rules](actions/export-all-alert-rules.md) | read | Exports all alert rules from Grafana. |
| [Get Alert Rule](actions/get-alert-rule.md) | read | Retrieves an alert rule from Grafana. |
| [Get Alert Rule Group](actions/get-alert-rule-group.md) | read | Retrieves an alert rule group from Grafana. |
| [List Alert Rules](actions/list-alert-rules.md) | read | Finds alert rules in Grafana. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List Playlists](actions/list-playlists.md) | read | Finds playlists in Grafana. |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard By UID](actions/get-dashboard-by-uid.md) | read | Retrieves a dashboard from Grafana by UID. |
| [Get Dashboard Version By UID](actions/get-dashboard-version-by-uid.md) | read | Retrieves a dashboard version from Grafana by UID. |
| [Get Dashboard Versions By UID](actions/get-dashboard-versions-by-uid.md) | read | Retrieves dashboard versions from Grafana by UID. |
| [List Search Sort Options](actions/list-search-sort-options.md) | read | Retrieves search sort options from Grafana. |
| [Search Resources](actions/search-resources.md) | read | Finds folders and dashboards in Grafana by query. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Source By Name](actions/get-data-source-by-name.md) | read | Retrieves a data source from Grafana by name. |
| [Get Data Source By UID](actions/get-data-source-by-uid.md) | read | Retrieves a data source from Grafana by UID. |
| [Get Data Source ID By Name](actions/get-data-source-id-by-name.md) | read | Retrieves a data source ID from Grafana by name. |
| [List Data Sources](actions/list-data-sources.md) | read | Finds data sources in Grafana. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder By UID](actions/get-folder-by-uid.md) | read | Retrieves a folder from Grafana by UID. |
| [Get Folder Descendant Counts](actions/get-folder-descendant-counts.md) | read | Retrieves descendant counts for a folder in Grafana. |
| [List Folders](actions/list-folders.md) | read | Finds folders in Grafana. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Library Element By Name](actions/get-library-element-by-name.md) | read | Retrieves a library element from Grafana by name. |
| [Get Library Element By UID](actions/get-library-element-by-uid.md) | read | Retrieves a library element from Grafana by UID. |
| [Get Library Element Connections](actions/get-library-element-connections.md) | read | Retrieves library element connections from Grafana. |
| [Get Playlist Items](actions/get-playlist-items.md) | read | Retrieves playlist items from Grafana. |
| [List Library Elements](actions/list-library-elements.md) | read | Finds library elements in Grafana. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Annotation By ID](actions/get-annotation-by-id.md) | read | Retrieves an annotation from Grafana by ID. |
| [List Annotations](actions/list-annotations.md) | read | Finds annotations in Grafana. |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Export Contact Points](actions/export-contact-points.md) | read | Exports contact points from Grafana. |
| [List Contact Points](actions/list-contact-points.md) | read | Finds contact points in Grafana. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Preferences](actions/get-organization-preferences.md) | read | Retrieves organization preferences from Grafana. |
| [List User Organizations](actions/list-user-organizations.md) | read | Finds organizations for the current user in Grafana. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder Permissions](actions/get-folder-permissions.md) | read | Retrieves folder permissions from Grafana. |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Export Notification Policy Tree](actions/export-notification-policy-tree.md) | read | Exports the notification policy tree from Grafana. |
| [Get Notification Policy Tree](actions/get-notification-policy-tree.md) | read | Retrieves the notification policy tree from Grafana. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Export Mute Timings](actions/export-mute-timings.md) | read | Exports mute timings from Grafana. |
| [Get Mute Timing](actions/get-mute-timing.md) | read | Retrieves a mute timing from Grafana. |
| [List Mute Timings](actions/list-mute-timings.md) | read | Finds mute timings in Grafana. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Source Health](actions/get-data-source-health.md) | read | Retrieves data source health from Grafana. |
| [Get Health](actions/get-health.md) | read | Retrieves instance health status from Grafana. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dashboard Tags](actions/get-dashboard-tags.md) | read | Retrieves dashboard tags from Grafana. |
| [List Annotation Tags](actions/list-annotation-tags.md) | read | Retrieves annotation tags from Grafana. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List User Teams](actions/list-user-teams.md) | read | Finds teams for the current user in Grafana. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Grafana. |
| [List Templates](actions/list-templates.md) | read | Finds templates in Grafana. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Grafana. |
| [Get User Preferences](actions/get-user-preferences.md) | read | Retrieves user preferences from Grafana. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get Playlist](actions/get-playlist.md) | read | Retrieves a playlist from Grafana. |

