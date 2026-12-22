# <img src="https://images.mindcloud.co/apps/icons/s-vahnar_1774881938331.png" alt="SVAHNAR logo" width="28" height="28"> SVAHNAR: Universal API

Build, deploy, and manage AI agents with SVAHNAR

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sVAHNAR/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.svahnar.com/
- **Vendor API docs:** https://docs.svahnar.com/docs/GetStarted/Overview/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Agent Configuration](actions/get-agent-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sVAHNAR/actions/get-agent-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  }
}'
```

## Actions (10)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from SVAHNAR. |
| [Delete Multiple Agents](actions/delete-multiple-agents.md) | delete | Deletes multiple agents from SVAHNAR. |
| [List All Agents](actions/list-all-agents.md) | read | Retrieves all agents from SVAHNAR. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Configuration](actions/get-agent-configuration.md) | read | Retrieves an agent configuration from SVAHNAR. |
| [Get Agent Details](actions/get-agent-details.md) | read | Retrieves agent details from SVAHNAR. |
| [Get Credits](actions/get-credits.md) | read |  |
| [Login](actions/login.md) | read |  |
| [Run Agent](actions/run-agent.md) | create | Runs an agent in SVAHNAR. |
| [Test Agent](actions/test-agent.md) | create | Tests an agent in SVAHNAR. |
| [Validate Agent Configuration](actions/validate-agent-configuration.md) | read | Validates an agent configuration in SVAHNAR. |

