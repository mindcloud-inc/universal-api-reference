# <img src="https://images.mindcloud.co/apps/icons/browser-act_1774977483509.png" alt="BrowserAct logo" width="28" height="28"> BrowserAct: Universal API

Run web scraping and browser automation workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/browserAct/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.browseract.com
- **Vendor API docs:** https://docs.browseract.com/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Official Workflow Templates](actions/list-official-workflow-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/list-official-workflow-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (12)

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Running Task](actions/cancel-running-task.md) | update | Updates a running task in BrowserAct to cancel execution. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from BrowserAct. |
| [Resume Paused Task](actions/resume-paused-task.md) | update | Updates a paused task in BrowserAct to resume execution. |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a task from BrowserAct. |
| [Retrieve Task Status](actions/retrieve-task-status.md) | read | Retrieves the current status of a task from BrowserAct. |
| [Run Official Workflow Template](actions/run-official-workflow-template.md) | create | Creates a new task in BrowserAct from an official workflow template. |
| [Run Workflow](actions/run-workflow.md) | create | Creates a new task in BrowserAct from a workflow. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Official Workflow Templates](actions/list-official-workflow-templates.md) | read | Retrieves official workflow templates from BrowserAct. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Official Workflow Template](actions/retrieve-official-workflow-template.md) | read | Retrieves an official workflow template from BrowserAct. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Supported Proxy Regions](actions/list-supported-proxy-regions.md) | read | Retrieves supported proxy regions from BrowserAct. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from BrowserAct. |
| [Retrieve Workflow](actions/retrieve-workflow.md) | read | Retrieves a workflow from BrowserAct. |

