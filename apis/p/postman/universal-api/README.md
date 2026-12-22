# <img src="https://images.mindcloud.co/apps/icons/postman_1774544156141.png" alt="Postman logo" width="28" height="28"> Postman: Universal API

Manage Postman workspaces, environments, monitors, and mock servers through the Postman API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/postman/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.postman.com/
- **Vendor API docs:** https://learning.postman.com/docs/developer/postman-api/intro-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postman/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create | Creates a new environment in Postman. |
| [Delete Environment](actions/delete-environment.md) | delete | Deletes an existing environment from Postman. |
| [Get Environment](actions/get-environment.md) | read | Retrieves details for an environment from Postman. |
| [List Environments](actions/list-environments.md) | read | Retrieves all accessible environments from Postman. |
| [Update Environment](actions/update-environment.md) | update | Updates an existing environment in Postman. |

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Monitor](actions/create-monitor.md) | create | Creates a new monitor in Postman. |
| [Delete Monitor](actions/delete-monitor.md) | delete | Deletes an existing monitor from Postman. |
| [Get Monitor](actions/get-monitor.md) | read | Retrieves details for a monitor from Postman. |
| [List Monitors](actions/list-monitors.md) | read | Retrieves all available monitors from Postman. |
| [Run Monitor](actions/run-monitor.md) | create | Runs an existing monitor in Postman. |
| [Update Monitor](actions/update-monitor.md) | update | Updates an existing monitor in Postman. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mock Server](actions/create-mock-server.md) | create | Creates a new mock server in Postman. |
| [Delete Mock Server](actions/delete-mock-server.md) | delete | Deletes an existing mock server from Postman. |
| [Get Mock Server](actions/get-mock-server.md) | read | Retrieves details for a mock server from Postman. |
| [List Mock Server Call Logs](actions/list-mock-server-call-logs.md) | read | Retrieves call logs for a mock server in Postman. |
| [List Mock Servers](actions/list-mock-servers.md) | read | Retrieves all mock servers from Postman. |
| [Publish Mock Server](actions/publish-mock-server.md) | update | Sets a mock server to public in Postman. |
| [Unpublish Mock Server](actions/unpublish-mock-server.md) | update | Sets a mock server to private in Postman. |
| [Update Mock Server](actions/update-mock-server.md) | update | Updates an existing mock server in Postman. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves authenticated user details and usage limits from Postman. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Postman. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from Postman. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves details for a workspace from Postman. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves all accessible workspaces from Postman. |
| [Update Workspace](actions/update-workspace.md) | update | Updates an existing workspace in Postman. |

