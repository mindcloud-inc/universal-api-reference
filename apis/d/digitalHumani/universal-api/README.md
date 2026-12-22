# Digital Humani: Universal API

Plant trees, browse projects, and report reforestation activity

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/digitalHumani/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.digitalhumani.com/
- **Vendor API docs:** https://docs.digitalhumani.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digitalHumani/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Authenticated User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from Digital Humani. |

### Enterprise

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enterprise](actions/get-enterprise.md) | read | Retrieves an enterprise from Digital Humani by ID. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a reforestation project from Digital Humani by ID. |
| [List Projects](actions/list-projects.md) | read | Lists reforestation projects in Digital Humani. |

### Tree Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enterprise Total Tree Count](actions/get-enterprise-total-tree-count.md) | read | Retrieves an enterprise's total tree count from Digital Humani. |
| [Get Enterprise Tree Count by Date Range](actions/get-enterprise-tree-count-by-date-range.md) | read | Retrieves an enterprise tree count from Digital Humani by date range. |
| [Get Enterprise Tree Count by Month](actions/get-enterprise-tree-count-by-month.md) | read | Retrieves an enterprise's monthly tree count from Digital Humani. |
| [Get User Tree Count](actions/get-user-tree-count.md) | read | Retrieves a user's tree count from Digital Humani. |

### Tree Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tree Request](actions/get-tree-request.md) | read | Retrieves a tree-planting request from Digital Humani by UUID. |
| [Plant Trees](actions/plant-trees.md) | create | Creates a tree-planting request in Digital Humani. |

