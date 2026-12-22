# <img src="https://images.mindcloud.co/apps/icons/316-3168671-companies-dont-really-use-illustrations-like-this-fogbugz-logo_1774375820005.png" alt="FogBugz logo" width="28" height="28"> FogBugz: Universal API

Track cases, manage projects, and support software teams

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fogBugz/latest
- **Category:** Productivity / Project Management
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://trial.fogbugz.com
- **Vendor API docs:** https://support.fogbugz.com/en-us/article/55730-fogbugz-api-introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Cases

| Action | Operation | Description |
| --- | --- | --- |
| [List Cases](actions/list-cases.md) | read | Retrieves cases from FogBugz. |
| [View Case](actions/view-case.md) | read | Retrieves case details from FogBugz. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from FogBugz. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from FogBugz. |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [List Milestones](actions/list-milestones.md) | read | Retrieves milestones from FogBugz. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from FogBugz. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Areas](actions/list-areas.md) | read | Retrieves areas from FogBugz. |
| [List Mailboxes](actions/list-mailboxes.md) | read | Retrieves mailboxes from FogBugz. |
| [List Priorities](actions/list-priorities.md) | read | Retrieves priorities from FogBugz. |
| [List Wikis](actions/list-wikis.md) | read | Retrieves wikis from FogBugz. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List People](actions/list-people.md) | read | Retrieves people from FogBugz. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [List Filters](actions/list-filters.md) | read | Retrieves filters from FogBugz. |

