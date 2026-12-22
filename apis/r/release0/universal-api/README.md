# <img src="https://images.mindcloud.co/apps/icons/release0_1774886932244.png" alt="Release0 logo" width="28" height="28"> Release0: Universal API

Build, publish, and analyze conversational agents and interactive forms for lead qualification, support, onboarding, and AI-driven chats.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/release0/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://release0.com
- **Vendor API docs:** https://docs.release0.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/release0/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Release0. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from Release0. |
| [Get Published Agent](actions/get-published-agent.md) | read | Retrieves the published version of a Release0 agent. |
| [Import Agent](actions/import-agent.md) | create | Imports an agent into Release0. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents in a Release0 workspace. |
| [List Linked Agents](actions/list-linked-agents.md) | read | Retrieves agents linked to a Release0 agent. |
| [Publish Agent](actions/publish-agent.md) | update | Publishes an agent for public access in Release0. |
| [Unpublish Agent](actions/unpublish-agent.md) | update | Unpublishes an agent from public access in Release0. |
| [Update Agent](actions/update-agent.md) | update | Updates an agent in Release0. |

### Analytics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Analytics Stats](actions/get-agent-analytics-stats.md) | read | Retrieves analytics stats for a Release0 agent. |

### Collaborator

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Collaborators](actions/list-agent-collaborators.md) | read | Retrieves collaborators for a Release0 agent. |

### Domain

| Action | Operation | Description |
| --- | --- | --- |
| [Create Domain](actions/create-domain.md) | create | Creates a custom domain in Release0. |
| [List Domains](actions/list-domains.md) | read | Retrieves custom domains from a Release0 workspace. |
| [Verify Domain](actions/verify-domain.md) | read | Checks whether a custom domain is verified in Release0. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Members](actions/list-workspace-members.md) | read | Retrieves members of a Release0 workspace. |

### Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Results](actions/list-agent-results.md) | read | Retrieves results for a Release0 agent. |

### Result Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Agent Result Logs](actions/list-agent-result-logs.md) | read | Retrieves execution logs for a Release0 agent result. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Release0. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Release0. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from a Release0 workspace. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Check Workspace Slug](actions/check-workspace-slug.md) | read | Checks whether a workspace slug is available in Release0. |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Release0. |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Release0. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces the current user can access in Release0. |
| [Update Workspace](actions/update-workspace.md) | update | Updates a workspace in Release0. |

