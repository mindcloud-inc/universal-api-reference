# <img src="https://images.mindcloud.co/apps/icons/agent700_1775756832048.png" alt="Agent700 logo" width="28" height="28"> Agent700: Universal API

Agent700 is an AgentOS platform for building, deploying, automating, and scaling secure private AI agents across workflows, QA, alignment data, and MCP operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/agent700/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 80
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.agent700.ai
- **Vendor API docs:** https://agent700.readme.io/reference/authentication-4

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agents](actions/list-agents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agent700/actions/list-agents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (80)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create |  |
| [Delete Agent](actions/delete-agent.md) | delete |  |
| [Get Agent by ID](actions/get-agent-details.md) | read |  |
| [List Agents](actions/list-agents.md) | read |  |
| [Duplicate Agent](actions/update-agent.md) | update |  |

### Agent Mcp Health

| Action | Operation | Description |
| --- | --- | --- |
| [MCP Health for Agent](actions/m-cp-health-for-agent.md) | read |  |

### Agent Mcp Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Read MCP Resource for Agent](actions/read-mcp-resource-for-agent.md) | read |  |

### Agent Mcp Server

| Action | Operation | Description |
| --- | --- | --- |
| [Add MCP Server to Agent](actions/add-mcp-server-to-agent.md) | create |  |
| [Configure Public MCP Servers for Agent](actions/configure-public-mcp-servers-for-agent.md) | update |  |
| [List MCP Servers for Agent](actions/list-mcp-servers-for-agent.md) | read |  |
| [Remove MCP Server from Agent](actions/remove-mcp-server-from-agent.md) | delete |  |
| [Restart MCP Server for Agent](actions/restart-mcp-server-for-agent.md) | update |  |
| [Toggle MCP Server Enabled State for Agent](actions/toggle-mcp-server-enabled-state-for-agent.md) | update |  |

### Agent Mcp Tool Call

| Action | Operation | Description |
| --- | --- | --- |
| [Call MCP Tool for Agent](actions/call-mcp-tool-for-agent.md) | create |  |

### Agent Mcp Tool Definition

| Action | Operation | Description |
| --- | --- | --- |
| [Get MCP Tool Definitions for Agent](actions/get-mcp-tool-definitions-for-agent.md) | read |  |

### Agent Sharing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Sharing Info](actions/get-agent-sharing-info.md) | read |  |
| [Update Agent Sharing](actions/update-agent-sharing.md) | create |  |

### Alignment Data

| Action | Operation | Description |
| --- | --- | --- |
| [Construct Alignment JSON](actions/construct-alignment-json.md) | read |  |
| [Construct Alignment JSON by Pattern](actions/construct-alignment-json-by-pattern.md) | read |  |
| [Create or Update Alignment Data](actions/create-or-update-alignment-data.md) | update |  |
| [Delete Alignment Data](actions/delete-alignment-data.md) | delete |  |
| [Get Alignment Data by Key](actions/get-alignment-data-by-key.md) | read |  |
| [List Alignment Data](actions/list-alignment-data.md) | read |  |
| [List Alignment Data Key-Value Pairs by Pattern](actions/list-alignment-data-key-value-pairs-by-pattern.md) | read |  |
| [Update or Rename Alignment Data](actions/update-or-rename-alignment-data.md) | update |  |

### App Password

| Action | Operation | Description |
| --- | --- | --- |
| [App Password Login](actions/app-password-login.md) | create |  |
| [Create App Password](actions/create-app-password.md) | create |  |
| [Delete App Password](actions/delete-app-password.md) | delete |  |
| [List App Passwords](actions/list-app-passwords.md) | read |  |

### Billing Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Billing Logs](actions/get-user-billing-logs.md) | read |  |

### Chat Response

| Action | Operation | Description |
| --- | --- | --- |
| [Chat Completion](actions/chat-completion.md) | read |  |
| [Chat Streaming (SSE)](actions/chat-streaming-sse.md) | read |  |

### Document Parse

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Document](actions/parse-document.md) | read |  |

### Mcp Capability

| Action | Operation | Description |
| --- | --- | --- |
| [Discover MCP Server Capabilities](actions/discover-mcp-server-capabilities.md) | read |  |

### Mcp Health

| Action | Operation | Description |
| --- | --- | --- |
| [MCP Health](actions/m-cp-health.md) | read |  |

### Mcp Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Read MCP Resource](actions/read-mcp-resource.md) | read |  |

### Mcp Server

| Action | Operation | Description |
| --- | --- | --- |
| [Add MCP Server with Validation](actions/add-mcp-server-with-validation.md) | create |  |
| [Bulk Add MCP Servers](actions/bulk-add-mcp-servers.md) | create |  |
| [Delete MCP Server](actions/delete-mcp-server.md) | delete |  |
| [List MCP Servers](actions/list-mcp-servers.md) | read |  |
| [Register MCP Server](actions/register-mcp-server.md) | create |  |
| [Test MCP Server Connection](actions/test-mcp-server-connection.md) | create |  |
| [Toggle MCP Server Enabled State](actions/toggle-mcp-server-enabled-state.md) | update |  |

### Mcp Server Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export MCP Server Configs](actions/export-mcp-server-configs.md) | read |  |

### Mcp Server Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate MCP Server URL](actions/validate-mcp-server-url.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create |  |
| [Get Organization Billing Logs](actions/get-organization-billing-logs.md) | read |  |
| [List My Organizations](actions/list-my-organizations.md) | read |  |

### Organization Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Organization](actions/add-user-to-organization.md) | create |  |
| [List Organization Members](actions/list-organization-members.md) | read |  |
| [Remove User from Organization](actions/remove-user-from-organization.md) | delete |  |

### Password Reset

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Password Reset](actions/complete-password-reset.md) | update |  |
| [Request Password Reset](actions/request-password-reset.md) | update |  |

### Qa Sheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create QA Sheet](actions/create-qa-sheet.md) | create |  |
| [Delete QA Sheet](actions/delete-qa-sheet.md) | delete |  |
| [Get QA Sheet](actions/get-qa-sheet.md) | read |  |
| [List QA Sheets for Agent](actions/list-qa-sheets-for-agent.md) | read |  |
| [Update QA Sheet (New Revision)](actions/update-qa-sheet-new-revision.md) | update |  |

### Rating

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rating](actions/create-rating.md) | create |  |
| [List Ratings for Agent](actions/list-ratings-for-agent.md) | read |  |
| [Update Rating](actions/update-rating.md) | update |  |

### Rating Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Ratings as CSV](actions/export-ratings-as-csv.md) | read |  |

### Realtime Session

| Action | Operation | Description |
| --- | --- | --- |
| [Socket.IO WebSocket Realtime API](actions/socket-io-web-socket-realtime-api.md) | read |  |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Email-Based Password Setup](actions/complete-email-based-password-setup.md) | update |  |
| [Email/Password Signup](actions/email-password-signup.md) | create |  |
| [Reset Password (Authenticated)](actions/reset-password-authenticated.md) | update |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Email/Password Login](actions/email-password-login.md) | create |  |
| [Google OAuth Callback (Token-Based)](actions/google-o-auth-callback-token-based.md) | create |  |
| [JWT Heartbeat](actions/j-wt-heartbeat.md) | read |  |
| [Logout](actions/logout.md) | delete |  |
| [Refresh Access Token](actions/refresh-access-token.md) | update |  |
| [Start Google OAuth Login](actions/start-google-o-auth-login.md) | read |  |

### Streaming Health

| Action | Operation | Description |
| --- | --- | --- |
| [SSE Streaming Health](actions/s-se-streaming-health.md) | read |  |

### Streaming Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Streaming Statistics](actions/streaming-statistics.md) | read |  |

### Url Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch URL Metadata](actions/fetch-url-metadata.md) | read |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create |  |
| [Get Workflow by ID](actions/get-workflow-by-id.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |
| [Update Workflow (New Revision)](actions/update-workflow-new-revision.md) | update |  |

### Workflow Revision

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Revision by ID](actions/get-workflow-revision-by-id.md) | read |  |

