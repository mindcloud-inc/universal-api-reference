# <img src="https://images.mindcloud.co/apps/icons/images-30_1776984049677.png" alt="OnePlan logo" width="28" height="28"> OnePlan: Universal API

OnePlan is a strategic portfolio and work management platform for plans, resources, tasks, status reports, costs, integrations, and portfolio execution data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/onePlan/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://oneplan.ai/
- **Vendor API docs:** https://my.oneplan.ai/ApiHelp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Security Groups](actions/get-security-groups.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onePlan/actions/get-security-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Child Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Child Plans](actions/get-child-plans.md) | read | Retrieves child plans from OnePlan. |

### Cost Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cost Categories Tree](actions/get-cost-categories-tree.md) | read | Retrieves the cost categories tree from OnePlan. |

### Enterprise Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enterprise Team](actions/get-enterprise-team.md) | read | Retrieves an enterprise team from OnePlan. |
| [List Enterprise Teams](actions/list-enterprise-teams.md) | read | Retrieves enterprise teams from OnePlan. |
| [List My Enterprise Teams](actions/list-my-enterprise-teams.md) | read | Retrieves your enterprise teams from OnePlan. |

### Enterprise Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Enterprise Team Members](actions/get-enterprise-team-members.md) | read | Retrieves enterprise team members from OnePlan. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read | Retrieves events from OnePlan. |

### Event Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Logs](actions/get-event-logs.md) | read | Retrieves event logs from OnePlan. |

### My Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Activities](actions/get-my-activities.md) | read | Retrieves your activities from OnePlan. |

### My Work Status Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Work Status Fields](actions/get-my-work-status-fields.md) | read | Retrieves My Work status fields from OnePlan. |

### My Work Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Work Tasks](actions/get-my-work-tasks.md) | read | Retrieves My Work tasks from OnePlan. |

### My Work Update

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Work Update](actions/get-my-work-update.md) | read | Retrieves a My Work update from OnePlan. |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Plans](actions/get-all-plans.md) | read | Retrieves plans from OnePlan. |

### Plan Level Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan Level Fields](actions/get-plan-level-fields.md) | read | Retrieves plan-level fields from OnePlan. |

### Plan Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tasks For Plan](actions/get-tasks-for-plan.md) | read | Retrieves tasks for a plan from OnePlan. |

### Plan Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team List For Plan](actions/get-team-list-for-plan.md) | read | Retrieves shared teams for a plan from OnePlan. |

### Plan User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan User List](actions/get-plan-user-list.md) | read | Retrieves plan users from OnePlan. |

### Process History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Process History](actions/get-process-history.md) | read | Retrieves process history from OnePlan. |

### Security Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Security Groups](actions/get-security-groups.md) | read | Retrieves security groups from OnePlan. |

### Status Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Report For Plan](actions/get-latest-report-for-plan.md) | read | Retrieves the latest report for a plan from OnePlan. |
| [Get My Status Reports](actions/get-my-status-reports.md) | read | Retrieves your status reports from OnePlan. |

### Status Report Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status Report PDF](actions/get-status-report-pdf.md) | read | Retrieves a status report PDF from OnePlan. |

### Status Report Ppt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status Report PPT](actions/get-status-report-ppt.md) | read | Retrieves a status report PowerPoint from OnePlan. |

### Status Report Word

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status Report Word](actions/get-status-report-word.md) | read | Retrieves a status report Word document from OnePlan. |

### Submitted Status Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submitted Reports For Approval](actions/get-submitted-reports-for-approval.md) | read | Retrieves submitted reports for approval from OnePlan. |

### Work Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Work Types For Plan](actions/get-work-types-for-plan.md) | read | Retrieves work types for a plan from OnePlan. |

### Workplan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workplan By ID](actions/get-workplan-by-id.md) | read | Retrieves a workplan from OnePlan. |

### Workplan Fragment

| Action | Operation | Description |
| --- | --- | --- |
| [List Workplan Fragments](actions/list-workplan-fragments.md) | read | Retrieves workplan fragments from OnePlan. |

### Workplan User Level

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workplan User Levels](actions/get-workplan-user-levels.md) | read | Retrieves workplan user levels from OnePlan. |

### Workplan Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workplan Versions](actions/get-workplan-versions.md) | read | Retrieves workplan versions from OnePlan. |

