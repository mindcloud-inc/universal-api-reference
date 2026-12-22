# <img src="https://images.mindcloud.co/apps/icons/atlassian_1774030532889.png" alt="Atlassian MCP logo" width="28" height="28"> Atlassian MCP: Universal API

Search Atlassian content and manage Jira and Confluence work

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/atlassianMCP/latest
- **Category:** Productivity / Project Management
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.atlassian.com/rovo
- **Vendor API docs:** https://support.atlassian.com/atlassian-rovo-mcp-server/docs/supported-tools/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Initialize Session](actions/initialize-session.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/atlassianMCP/actions/initialize-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Confluence - Create Footer Comment](actions/confluence-create-footer-comment.md) | create | Creates a Confluence footer comment in Atlassian MCP. |
| [Confluence - Create Inline Comment](actions/confluence-create-inline-comment.md) | create | Creates a Confluence inline comment in Atlassian MCP. |
| [Jira - Add Comment](actions/jira-add-comment.md) | create | Adds a comment to a Jira issue in Atlassian MCP. |

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Shared Platform - Fetch](actions/shared-platform-fetch.md) | read | Fetches Jira or Confluence content by ARI in Atlassian MCP. |

### Issue Types

| Action | Operation | Description |
| --- | --- | --- |
| [Jira - List Project Issue Types](actions/jira-list-project-issue-types.md) | read | Retrieves Jira project issue types from Atlassian MCP. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Jira - Create Issue](actions/jira-create-issue.md) | create | Creates a Jira issue in Atlassian MCP. |
| [Jira - Edit Issue](actions/jira-edit-issue.md) | update | Updates a Jira issue in Atlassian MCP. |
| [Jira - Get Issue](actions/jira-get-issue.md) | read | Retrieves a Jira issue by ID or key from Atlassian MCP. |
| [Jira - Search Issues](actions/jira-search-issues.md) | read | Searches Jira issues by JQL in Atlassian MCP. |
| [Jira - Transition Issue](actions/jira-transition-issue.md) | update | Transitions a Jira issue in Atlassian MCP. |

### Mcp Session

| Action | Operation | Description |
| --- | --- | --- |
| [Initialize Session](actions/initialize-session.md) | read | Initializes an Atlassian MCP session. |
| [Notify Initialized](actions/notify-initialized.md) | read | Sends the MCP initialized notification to Atlassian MCP. |

### Mcp Tool

| Action | Operation | Description |
| --- | --- | --- |
| [List Tools](actions/list-tools.md) | read | Retrieves supported Atlassian MCP tools. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Confluence - Create Page](actions/confluence-create-page.md) | create | Creates a Confluence page in Atlassian MCP. |
| [Confluence - Get Page](actions/confluence-get-page.md) | read | Retrieves a Confluence page by ID from Atlassian MCP. |
| [Confluence - List Page Descendants](actions/confluence-list-page-descendants.md) | read | Retrieves descendant pages for a Confluence page. |
| [Confluence - List Space Pages](actions/confluence-list-space-pages.md) | read | Retrieves pages from a Confluence space in Atlassian MCP. |
| [Confluence - Search Pages](actions/confluence-search-pages.md) | read | Searches Confluence content by CQL in Atlassian MCP. |
| [Confluence - Update Page](actions/confluence-update-page.md) | update | Updates a Confluence page in Atlassian MCP. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Jira - List Visible Projects](actions/jira-list-visible-projects.md) | read | Retrieves Jira projects the user can access in Atlassian MCP. |

### Results

| Action | Operation | Description |
| --- | --- | --- |
| [Shared Platform - Search](actions/shared-platform-search.md) | read | Searches Jira and Confluence content in Atlassian MCP. |

### Sites

| Action | Operation | Description |
| --- | --- | --- |
| [Shared Platform - List Accessible Resources](actions/shared-platform-list-accessible-resources.md) | read | Retrieves accessible Atlassian cloud sites from Atlassian MCP. |

### Spaces

| Action | Operation | Description |
| --- | --- | --- |
| [Confluence - List Spaces](actions/confluence-list-spaces.md) | read | Retrieves Confluence spaces from Atlassian MCP. |

### Transitions

| Action | Operation | Description |
| --- | --- | --- |
| [Jira - List Issue Transitions](actions/jira-list-issue-transitions.md) | read | Retrieves available Jira issue transitions from Atlassian MCP. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Jira - Lookup Account ID](actions/jira-lookup-account-id.md) | read | Finds a Jira account ID by name or email. |
| [Shared Platform - Get Current User](actions/shared-platform-get-current-user.md) | read | Retrieves current Atlassian user details from Atlassian MCP. |

### Worklogs

| Action | Operation | Description |
| --- | --- | --- |
| [Jira - Add Worklog](actions/jira-add-worklog.md) | create | Adds a worklog to a Jira issue in Atlassian MCP. |

