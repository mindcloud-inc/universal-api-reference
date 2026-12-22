# <img src="https://images.mindcloud.co/apps/icons/olvy_1775164879518.png" alt="Olvy logo" width="28" height="28"> Olvy: Universal API

Olvy centralizes customer feedback, issues, contacts, release notes, and surveys in a workspace-scoped GraphQL API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/olvy/latest
- **Category:** Support / Customer Success
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://olvy.co
- **Vendor API docs:** https://app.olvy.co/settings/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query](actions/query.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/olvy/actions/query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (7)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves category details from Olvy. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Olvy. |

### Email Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Email](actions/validate-email.md) | read | Validates an email address in Olvy. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves project details from Olvy. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Olvy. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organisation](actions/get-organisation.md) | read | Retrieves organisation details from Olvy. |
| [Query](actions/query.md) | read | Makes an authenticated raw API request to Olvy. |

