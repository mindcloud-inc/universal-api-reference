# <img src="https://images.mindcloud.co/apps/icons/favicon-www-freelo-io-48x48_1776106429061.png" alt="Freelo logo" width="28" height="28"> Freelo: Universal API

Manage projects, tasks, comments, and time tracking

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freelo/latest
- **Category:** Productivity / Project Management
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.freelo.io
- **Vendor API docs:** https://api.freelo.io/docs/v1/freelo-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freelo/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List All Projects](actions/list-all-projects.md) | read | Retrieves all accessible projects from Freelo. |
| [List Projects](actions/list-projects.md) | read | Retrieves own active projects from Freelo. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Freelo. |
| [List Users](actions/list-users.md) | read | Retrieves visible coworkers from Freelo. |

