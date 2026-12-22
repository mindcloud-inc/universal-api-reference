# <img src="https://images.mindcloud.co/apps/icons/favicon-10_1775159455266.png" alt="Cryotos logo" width="28" height="28"> Cryotos: Universal API

Cryotos is a maintenance, asset, and field service operations platform for work requests, work orders, and maintenance teams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cryotos/latest
- **Category:** Support / Field Service
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cryotos.com
- **Vendor API docs:** https://www.cryotos.com/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryotos/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Authentication Response

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read |  |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Template Category Counts By Type](actions/get-workflow-template-category-counts-by-type.md) | read |  |
| [List Workflow Template Categories](actions/list-workflow-template-categories.md) | read |  |
| [Search Workflow Template Categories](actions/search-workflow-template-categories.md) | read |  |

### Current Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Organization](actions/get-current-organization.md) | read |  |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Email Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Email Template](actions/get-email-template.md) | read |  |
| [List Email Templates](actions/list-email-templates.md) | read |  |
| [Search Email Templates](actions/search-email-templates.md) | read |  |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Aisles](actions/list-aisles.md) | read |  |
| [List Bin Locations](actions/list-bin-locations.md) | read |  |
| [List Bins](actions/list-bins.md) | read |  |
| [List Racks](actions/list-racks.md) | read |  |
| [List Shelves](actions/list-shelves.md) | read |  |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [List Email Broadcast Schedules](actions/list-email-broadcast-schedules.md) | read |  |

### Service Requests

| Action | Operation | Description |
| --- | --- | --- |
| [List Requests](actions/list-requests.md) | read |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |
| [List Public Templates](actions/list-public-templates.md) | read |  |
| [List Template Histories By Workflow ID](actions/list-template-histories-by-workflow-id.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

