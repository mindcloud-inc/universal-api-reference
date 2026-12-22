# <img src="https://images.mindcloud.co/apps/icons/testomato_1776111403452.png" alt="Testomato logo" width="28" height="28"> Testomato: Universal API

Testomato REST API wrapper for website monitoring, project management, and check results.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/testomato/latest
- **Category:** IT Operations / Observability
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.testomato.com
- **Vendor API docs:** https://help.testomato.com/api/testomato-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API token](actions/verify-api-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/verify-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get API token](actions/get-api-token.md) | create | Generates an API token in Testomato. |
| [Verify API token](actions/verify-api-token.md) | read | Verifies an API token in Testomato. |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [Get test](actions/get-test.md) | read | Retrieves a test from Testomato. |
| [Start project group](actions/start-project-group.md) | read | Starts a project group of checks in Testomato. |
| [Uptime](actions/uptime.md) | read | Retrieves project uptime data from Testomato. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Add user to project](actions/add-user-to-project.md) | create | Adds a user to a Testomato project. |
| [Get project](actions/get-project.md) | read | Retrieves a project from Testomato. |
| [New project](actions/new-project.md) | create | Creates a new project in Testomato. |
| [Project delete](actions/project-delete.md) | delete | Deletes an existing project from Testomato. |
| [Project groups](actions/project-groups.md) | read | Retrieves project groups from Testomato. |
| [Project notifications](actions/project-notifications.md) | read | Retrieves project notification settings from Testomato. |
| [Project permissions](actions/project-permissions.md) | read | Retrieves project permissions from Testomato. |
| [Project results](actions/project-results.md) | read | Retrieves project check results from Testomato. |
| [Project roles](actions/project-roles.md) | read | Retrieves project roles from Testomato. |
| [Project status](actions/project-status.md) | read | Retrieves project status from Testomato. |
| [Project update](actions/project-update.md) | update | Updates an existing project in Testomato. |
| [Project users](actions/project-users.md) | read | Retrieves project users from Testomato. |
| [Response times](actions/response-times.md) | read | Retrieves project response times from Testomato. |
| [Simplified project status](actions/simplified-project-status.md) | read | Retrieves simplified project status from Testomato. |
| [Starting project](actions/starting-project.md) | read | Starts all checks in a Testomato project. |
| [Update notifications](actions/update-notifications.md) | update | Updates project notification settings in Testomato. |

