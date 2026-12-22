# <img src="https://images.mindcloud.co/apps/icons/beyond-presence-icon_1777055910855.png" alt="Beyond Presence logo" width="28" height="28"> Beyond Presence: Universal API

Manage Beyond Presence agents, avatars, calls, and external API configs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/beyondPresence/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://beyondpresence.ai
- **Vendor API docs:** https://docs.bey.dev/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beyondPresence/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Beyond Presence. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from Beyond Presence. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from Beyond Presence. |
| [List Agents](actions/list-agents.md) | read | Retrieves available agents from Beyond Presence. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Beyond Presence. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Verify API Key](actions/verify-api-key.md) | read | Verifies a Beyond Presence API key. |

### Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Get Avatar](actions/get-avatar.md) | read | Retrieves an avatar from Beyond Presence. |
| [List Avatars](actions/list-avatars.md) | read | Retrieves available avatars from Beyond Presence. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create | Creates a new call in Beyond Presence. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Beyond Presence. |
| [List Calls](actions/list-calls.md) | read | Retrieves agent-managed calls from Beyond Presence. |

### Call Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Call Messages](actions/list-call-messages.md) | read | Retrieves transcribed messages from a Beyond Presence call. |

### External Api Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Create External API Configuration](actions/create-external-api-configuration.md) | create | Creates a new external API configuration in Beyond Presence. |
| [Delete External API Configuration](actions/delete-external-api-configuration.md) | delete | Deletes an external API configuration from Beyond Presence. |
| [Get External API Configuration](actions/get-external-api-configuration.md) | read | Retrieves an external API configuration from Beyond Presence. |
| [List External API Configurations](actions/list-external-api-configurations.md) | read | Retrieves external API configurations from Beyond Presence. |

