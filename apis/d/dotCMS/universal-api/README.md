# <img src="https://images.mindcloud.co/apps/icons/dotcms-square-icon_1775485047065.png" alt="DotCMS logo" width="28" height="28"> DotCMS: Universal API

DotCMS is a hybrid CMS and digital experience platform for managing content, pages, sites, workflows, users, templates, and related administrative resources through a large REST API surface.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dotCMS/latest
- **Category:** Website & App Building / CMS
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dotcms.com/
- **Vendor API docs:** https://dev.dotcms.com/docs/rest-apis

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotCMS/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Export Categories](actions/export-categories.md) | read | Retrieves category records as a CSV export from DotCMS. |
| [List Categories](actions/list-categories.md) | read | Retrieves category records available in DotCMS. |

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Configuration](actions/get-app-configuration.md) | read | Retrieves app configuration settings from DotCMS. |
| [Get Content Type Base Types](actions/get-content-type-base-types.md) | read | Retrieves base content type definitions from DotCMS. |
| [Get Current Site](actions/get-current-site.md) | read | Retrieves the current site from DotCMS. |
| [Get Default Site](actions/get-default-site.md) | read | Retrieves the default site from DotCMS. |
| [Get Health](actions/get-health.md) | read | Retrieves overall health status from DotCMS. |
| [Get Health Liveness](actions/get-health-liveness.md) | read | Retrieves liveness health status from DotCMS. |
| [Get Health Readiness](actions/get-health-readiness.md) | read | Retrieves readiness health status from DotCMS. |
| [Get Health Status](actions/get-health-status.md) | read | Retrieves system health flags from DotCMS. |
| [List Apps](actions/list-apps.md) | read | Finds available apps in DotCMS by filter. |
| [List Content Types](actions/list-content-types.md) | read | Retrieves content type records from DotCMS. |
| [List Field Types](actions/list-field-types.md) | read | Retrieves available field types from DotCMS. |
| [List Languages](actions/list-languages.md) | read | Retrieves configured language records from DotCMS. |
| [List Languages V2](actions/list-languages-v2.md) | read | Retrieves languages for content in DotCMS. |
| [List Relationship Cardinalities](actions/list-relationship-cardinalities.md) | read | Retrieves relationship cardinality options from DotCMS. |
| [List Site Thumbnails](actions/list-site-thumbnails.md) | read | Retrieves site thumbnail data from DotCMS. |
| [List Sites](actions/list-sites.md) | read | Retrieves accessible site records from DotCMS. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Menus](actions/get-menus.md) | read | Retrieves available navigation menus from DotCMS. |
| [List Page Types](actions/list-page-types.md) | read | Retrieves page content type records from DotCMS. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Permissions](actions/list-permissions.md) | read | Retrieves permission metadata definitions from DotCMS. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Role Layouts](actions/list-role-layouts.md) | read | Retrieves role layout records from DotCMS. |
| [List Roles](actions/list-roles.md) | read | Retrieves root role records from DotCMS. |
| [Search Roles](actions/search-roles.md) | read | Finds roles in DotCMS by name, key, or ID. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Finds tags in DotCMS by search criteria. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves available template records from DotCMS. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Filter Users](actions/filter-users.md) | read | Finds users in DotCMS by filter criteria. |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from DotCMS. |
| [Get Login As Data](actions/get-login-as-data.md) | read | Retrieves impersonation candidate users from DotCMS. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Actionlets](actions/list-workflow-actionlets.md) | read | Retrieves available workflow actionlets from DotCMS. |
| [List Workflow Schemes](actions/list-workflow-schemes.md) | read | Retrieves workflow scheme records from DotCMS. |

