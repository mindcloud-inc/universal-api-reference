# <img src="https://images.mindcloud.co/apps/icons/phantom-buster_1773691764542.png" alt="PhantomBuster logo" width="28" height="28"> PhantomBuster: Universal API

Launch agents, manage scripts, and access PhantomBuster data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/phantomBuster/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://phantombuster.com
- **Vendor API docs:** https://hub.phantombuster.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Branches](actions/list-branches.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/list-branches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an agent from PhantomBuster. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from PhantomBuster. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from PhantomBuster. |
| [List Deleted Agents](actions/list-deleted-agents.md) | read | Retrieves deleted agents from PhantomBuster. |
| [Save Agent](actions/save-agent.md) | update | Updates an agent in PhantomBuster. |
| [Stop Agent](actions/stop-agent.md) | update | Stops a running agent in PhantomBuster. |

### Agentgroup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Agent Groups](actions/get-organization-agent-groups.md) | read | Retrieves organization agent groups from PhantomBuster. |

### Agentlaunch

| Action | Operation | Description |
| --- | --- | --- |
| [Launch Agent](actions/launch-agent.md) | create | Launches an agent in PhantomBuster. |
| [Schedule Agent Launch](actions/schedule-agent-launch.md) | create | Schedules an agent launch in PhantomBuster. |

### Agentoutput

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Output](actions/get-agent-output.md) | read | Retrieves agent output from PhantomBuster. |

### Branch

| Action | Operation | Description |
| --- | --- | --- |
| [Compare Branches](actions/compare-branches.md) | read | Retrieves differences between branches in PhantomBuster. |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from PhantomBuster. |

### Container

| Action | Operation | Description |
| --- | --- | --- |
| [Get Container](actions/get-container.md) | read | Retrieves a container from PhantomBuster. |
| [List Containers](actions/list-containers.md) | read | Retrieves containers from PhantomBuster. |
| [List Running Containers](actions/list-running-containers.md) | read | Retrieves running containers from PhantomBuster. |

### Containeroutput

| Action | Operation | Description |
| --- | --- | --- |
| [Get Container Output](actions/get-container-output.md) | read | Retrieves container output from PhantomBuster. |

### Crmaccess

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization CRM Access](actions/get-organization-crm-access.md) | read | Retrieves organization CRM access from PhantomBuster. |

### Crmresource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization CRM Resources](actions/get-organization-crm-resources.md) | read | Retrieves organization CRM resources from PhantomBuster. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Location](actions/get-ip-location.md) | read | Retrieves IP location details from PhantomBuster. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from PhantomBuster. |

### Organizationresource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Resources](actions/get-organization-resources.md) | read | Retrieves organization resources from PhantomBuster. |

### Script

| Action | Operation | Description |
| --- | --- | --- |
| [Get Script](actions/get-script.md) | read | Retrieves a script from PhantomBuster. |
| [List Scripts](actions/list-scripts.md) | read | Retrieves scripts from PhantomBuster. |

### Scriptcode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Script Code](actions/get-script-code.md) | read | Retrieves script code from PhantomBuster. |

