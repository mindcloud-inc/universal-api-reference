# <img src="https://images.mindcloud.co/apps/icons/favicon-home-walla-my-48x48-1_1777036769225.png" alt="Walla Form logo" width="28" height="28"> Walla Form: Universal API

Access Walla workspaces, forms, columns, and response data through Walla's official response API using HTTP Basic authentication with client ID and API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wallaForm/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://walla.my
- **Vendor API docs:** https://home.walla.my/en/help-center/%EC%9D%91%EB%8B%B5-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wallaForm/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Column Metadata](actions/get-column-metadata.md) | read |  |
| [Get Project Columns](actions/get-project-columns.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Check Customer Key Exists](actions/check-customer-key-exists.md) | read |  |
| [List Customer Keys](actions/list-customer-keys.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Project Responses](actions/download-project-responses.md) | read |  |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response by Customer Key](actions/get-response-by-customer-key.md) | read |  |
| [Get Response by Response Key](actions/get-response-by-response-key.md) | read |  |
| [Query Responses by Date Range](actions/query-responses-by-date-range.md) | read |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [Get Workspace Key by Project Key](actions/get-workspace-key-by-project-key.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |

