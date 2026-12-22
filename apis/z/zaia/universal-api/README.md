# <img src="https://images.mindcloud.co/apps/icons/zaia_1776266924181.png" alt="Zaia logo" width="28" height="28"> Zaia: Universal API

Manage AI agents, squads, workflows, channels, and support

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zaia/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zaia.app/en
- **Vendor API docs:** https://docs.zaia.app

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zaia/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from your Zaia workspace. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from your Zaia workspace. |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [List Components](actions/list-components.md) | read | Retrieves components from your Zaia workspace. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from your Zaia workspace. |

### Datagrid

| Action | Operation | Description |
| --- | --- | --- |
| [List Datagrids](actions/list-datagrids.md) | read | Retrieves datagrids from your Zaia workspace. |

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [List Datasets](actions/list-datasets.md) | read | Retrieves datasets from your Zaia workspace. |

### Execution

| Action | Operation | Description |
| --- | --- | --- |
| [List Executions](actions/list-executions.md) | read | Retrieves executions from your Zaia workspace. |

### External User

| Action | Operation | Description |
| --- | --- | --- |
| [List External Users](actions/list-external-users.md) | read | Retrieves external users from your Zaia workspace. |

### Llm Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List LLM Providers](actions/list-llm-providers.md) | read | Retrieves LLM providers from your Zaia workspace. |

### Llm Provider Option

| Action | Operation | Description |
| --- | --- | --- |
| [List LLM Provider Options](actions/list-llm-provider-options.md) | read | Retrieves LLM provider options from your Zaia workspace. |

### Mcp

| Action | Operation | Description |
| --- | --- | --- |
| [List MCPs](actions/list-mcps.md) | read | Retrieves MCPs from your Zaia workspace. |

### Mcp Option

| Action | Operation | Description |
| --- | --- | --- |
| [List MCP Options](actions/list-mcp-options.md) | read | Retrieves MCP options from your Zaia workspace. |

### Responder

| Action | Operation | Description |
| --- | --- | --- |
| [List Responders](actions/list-responders.md) | read | Retrieves responder identities from your Zaia workspace. |

### Squad

| Action | Operation | Description |
| --- | --- | --- |
| [List Squads](actions/list-squads.md) | read | Retrieves squads from your Zaia workspace. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Zaia. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Zaia. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from your Zaia workspace. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from your Zaia workspace. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Zaia. |

### Ticketing Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Ticketing Teams](actions/list-ticketing-teams.md) | read | Retrieves ticketing teams from your Zaia workspace. |

