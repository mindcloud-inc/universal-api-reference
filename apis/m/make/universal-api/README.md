# <img src="https://images.mindcloud.co/apps/icons/make_1776267481211.png" alt="Make logo" width="28" height="28"> Make: Universal API

Make is a visual workflow automation platform for building and managing automations, AI agents, and integrations across business systems.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/make/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.make.com/en
- **Vendor API docs:** https://developers.make.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Authorization](actions/get-current-authorization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/make/actions/get-current-authorization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Ai Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List AI Agents](actions/list-ai-agents.md) | read | Lists AI agents for the specified team. |

### Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Authorization](actions/get-current-authorization.md) | read | Returns current authorization details for the authenticated user, including the token scopes and authentication method used. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read | Lists connections for the specified team. |

### Credential Request

| Action | Operation | Description |
| --- | --- | --- |
| [List Credential Requests](actions/list-credential-requests.md) | read | Lists credential requests for the specified team. |

### Custom Property Structure

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Property Structures](actions/list-custom-property-structures.md) | read | Lists custom property structures for the specified organization. |

### Data Store

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Stores](actions/list-data-stores.md) | read | Lists data stores for the specified team. |

### Data Structure

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Structures](actions/list-data-structures.md) | read | Lists data structures for the specified team. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Lists devices for the specified team. |

### Hook

| Action | Operation | Description |
| --- | --- | --- |
| [List Hooks](actions/list-hooks.md) | read | Lists hooks for the specified team. |

### Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Keys](actions/list-keys.md) | read | Lists keys in the specified team's custom keychain. |

### Llm Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List LLM Providers](actions/list-llm-providers.md) | read | Lists LLM providers for the specified team. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Lists notifications for the authenticated user. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Lists the organizations where the authenticated user is a member. |

### Scenario

| Action | Operation | Description |
| --- | --- | --- |
| [List Scenarios](actions/list-scenarios.md) | read | Lists scenarios for the specified team. |

### Scenario Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scenario Folder](actions/create-scenario-folder.md) | create | Creates a scenario folder in the specified team. |
| [List Scenario Folders](actions/list-scenario-folders.md) | read | Lists scenario folders for the specified team. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Lists the teams in the specified organization. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Lists templates for the specified team. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Returns details for the authenticated user. |

### User Role

| Action | Operation | Description |
| --- | --- | --- |
| [List User Roles](actions/list-user-roles.md) | read | Lists available user role definitions, including role IDs and names. |

