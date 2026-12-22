# <img src="https://images.mindcloud.co/apps/icons/evalumo_1774977928938.png" alt="Evalumo logo" width="28" height="28"> Evalumo: Universal API

Create projects, estimate costs, and manage construction workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/evalumo/latest
- **Category:** Productivity / Project Management
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.evalumo.com
- **Vendor API docs:** https://evalumo.apidocumentation.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evalumo/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Exported Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Exported Project](actions/get-exported-project.md) | read | Finds an exported project in Evalumo by ID or name. |
| [List Exported Projects](actions/list-exported-projects.md) | read | Retrieves exported project records from your Evalumo account. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Update Project Category](actions/update-project-category.md) | update | Updates a project category in Evalumo. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Evalumo. |
| [List Projects](actions/list-projects.md) | read | Retrieves project records from your Evalumo account. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Evalumo. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Evalumo. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Subscribe To Export Webhook](actions/subscribe-to-export-webhook.md) | create | Creates an export webhook subscription in Evalumo. |

