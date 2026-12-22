# <img src="https://images.mindcloud.co/apps/icons/strategypoint-icon_1775486604090.png" alt="Strategypoint logo" width="28" height="28"> Strategypoint: Universal API

ClearPoint Strategy API access for scorecards, objectives, measures, initiatives, action items, risks, reports, users, and related strategic planning resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/strategypoint/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clearpointstrategy.com/
- **Vendor API docs:** https://developer.clearpointstrategy.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Scorecards](actions/list-scorecards.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/list-scorecards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Actions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Item](actions/get-action-item.md) | read | Retrieves an action item from Strategypoint. |
| [List Action Items](actions/list-action-items.md) | read | Retrieves action items from Strategypoint. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment](actions/get-attachment.md) | read | Retrieves an attachment from Strategypoint. |
| [List Attachments](actions/list-attachments.md) | read | Retrieves attachments from Strategypoint. |

### Favorite

| Action | Operation | Description |
| --- | --- | --- |
| [Check Favorite](actions/check-favorite.md) | read | Checks favorites in Strategypoint. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a file from Strategypoint. |
| [List Files](actions/list-files.md) | read | Retrieves files from Strategypoint. |

### Goal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Goal](actions/get-goal.md) | read | Retrieves a goal from Strategypoint. |
| [List Goals](actions/list-goals.md) | read | Retrieves goals from Strategypoint. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Strategypoint. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Strategypoint. |

### Initiative

| Action | Operation | Description |
| --- | --- | --- |
| [Get Initiative](actions/get-initiative.md) | read | Retrieves an initiative from Strategypoint. |
| [List Initiatives](actions/list-initiatives.md) | read | Retrieves initiatives from Strategypoint. |

### Measure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Measure](actions/get-measure.md) | read | Retrieves a measure from Strategypoint. |
| [List Measures](actions/list-measures.md) | read | Retrieves measures from Strategypoint. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification](actions/get-notification.md) | read | Retrieves a notification from Strategypoint. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Strategypoint. |

### Objectives

| Action | Operation | Description |
| --- | --- | --- |
| [Get Objective](actions/get-objective.md) | read | Retrieves an objective from Strategypoint. |
| [List Objectives](actions/list-objectives.md) | read | Retrieves objectives from Strategypoint. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves a report from Strategypoint. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from Strategypoint. |

### Risk

| Action | Operation | Description |
| --- | --- | --- |
| [Get Risk](actions/get-risk.md) | read | Retrieves a risk from Strategypoint. |
| [List Risks](actions/list-risks.md) | read | Retrieves risks from Strategypoint. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedule](actions/get-schedule.md) | read | Retrieves a schedule from Strategypoint. |
| [List Schedules](actions/list-schedules.md) | read | Retrieves schedules from Strategypoint. |

### Scorecards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scorecard](actions/get-scorecard.md) | read | Retrieves a scorecard from Strategypoint. |
| [List Scorecards](actions/list-scorecards.md) | read | Retrieves scorecards from Strategypoint. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds matching elements in Strategypoint. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Strategypoint. |
| [List Users](actions/list-users.md) | read | Retrieves users from Strategypoint. |

