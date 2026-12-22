# <img src="https://images.mindcloud.co/apps/icons/favicon-y4jpfl_1776269899954.png" alt="Hasura logo" width="28" height="28"> Hasura: Universal API

Manage Hasura Cloud projects and tenant metadata through the Hasura Cloud GraphQL API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hasura/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hasura.io
- **Vendor API docs:** https://hasura.io/docs/2.0/api-reference/cloud-api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasura/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Hasura Cloud. |
| [Delete Tenant](actions/delete-tenant.md) | delete | Deletes a tenant from Hasura Cloud. |
| [Get Project Tenant ID](actions/get-project-tenant-id.md) | read | Retrieves a Hasura project tenant ID. |
| [Get Tenant Details](actions/get-tenant-details.md) | read | Retrieves tenant details from Hasura Cloud. |
| [Get Tenant ENV Vars](actions/get-tenant-env-vars.md) | read | Retrieves tenant environment variables from Hasura Cloud. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Hasura Cloud. |
| [Update Tenant ENV Vars](actions/update-tenant-env-vars.md) | update | Updates tenant environment variables in Hasura Cloud. |

