# <img src="https://images.mindcloud.co/apps/icons/cloud-cli_1775760164337.png" alt="Cloud CLI logo" width="28" height="28"> Cloud CLI: Universal API

Launch, share, and manage cloud coding environments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cloudCLI/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudcli.ai
- **Vendor API docs:** https://developer.cloudcli.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List AI Agent Models](actions/list-ai-agent-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudCLI/actions/list-ai-agent-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create | Creates a new environment in Cloud CLI. |
| [Delete Environment](actions/delete-environment.md) | delete | Deletes an existing environment from Cloud CLI. |
| [Get Environment](actions/get-environment.md) | read | Retrieves an environment from Cloud CLI. |
| [List Environments](actions/list-environments.md) | read | Retrieves environments from Cloud CLI. |
| [Start Environment](actions/start-environment.md) | update | Starts an existing environment in Cloud CLI. |
| [Stop Environment](actions/stop-environment.md) | update | Stops an existing environment in Cloud CLI. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Agent Models](actions/list-ai-agent-models.md) | read | Retrieves supported AI agent models from Cloud CLI. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get SSH Credentials](actions/get-ssh-credentials.md) | read | Retrieves SSH credentials for a Cloud CLI environment. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Execute AI Agent](actions/execute-ai-agent.md) | create | Runs an AI agent in a Cloud CLI environment. |

