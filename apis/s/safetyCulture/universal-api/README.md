# <img src="https://images.mindcloud.co/apps/icons/unnamed_1773347580409.png" alt="SafetyCulture logo" width="28" height="28"> SafetyCulture: Universal API

Run inspections, manage actions, and resolve issues in SafetyCulture

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/safetyCulture/latest
- **Category:** Support / Field Service
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://safetyculture.com
- **Vendor API docs:** https://developer.safetyculture.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Groups and Organizations](actions/list-groups-and-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/safetyCulture/actions/list-groups-and-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new action in SafetyCulture. |
| [Get Action](actions/get-action.md) | read | Retrieves an action from SafetyCulture. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from SafetyCulture. |

### Action Assignees

| Action | Operation | Description |
| --- | --- | --- |
| [Update Action Assignees](actions/update-action-assignees.md) | update | Updates action assignees in SafetyCulture. |

### Action Due Date

| Action | Operation | Description |
| --- | --- | --- |
| [Update Action Due Date](actions/update-action-due-date.md) | update | Updates an action due date in SafetyCulture. |

### Action Priority

| Action | Operation | Description |
| --- | --- | --- |
| [Update Action Priority](actions/update-action-priority.md) | update | Updates an action priority in SafetyCulture. |

### Action Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Action Status](actions/update-action-status.md) | update | Updates an action status in SafetyCulture. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups and Organizations](actions/list-groups-and-organizations.md) | read | Retrieves groups and organizations from SafetyCulture. |

### Inspection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inspection](actions/get-inspection.md) | read | Retrieves an inspection from SafetyCulture. |
| [Search Modified Inspections](actions/search-modified-inspections.md) | read | Finds modified inspections in SafetyCulture. |
| [Start Inspection](actions/start-inspection.md) | create | Creates a new inspection in SafetyCulture. |
| [Update Inspection](actions/update-inspection.md) | update | Updates an inspection in SafetyCulture. |

### Inspection Answers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inspection Answers](actions/get-inspection-answers.md) | read | Retrieves inspection answers from SafetyCulture. |

### Inspection Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Inspection](actions/complete-inspection.md) | update | Completes an inspection in SafetyCulture. |

### Inspection Deep Link

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Inspection Deep Link](actions/generate-inspection-deep-link.md) | read | Generates an inspection deep link in SafetyCulture. |

### Inspection Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inspection Details](actions/get-inspection-details.md) | read | Retrieves inspection details from SafetyCulture. |

### Inspection Media

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Selected Media](actions/retrieve-selected-media.md) | read | Retrieves selected inspection media from SafetyCulture. |

### Inspection Owner

| Action | Operation | Description |
| --- | --- | --- |
| [Set Inspection Owner](actions/set-inspection-owner.md) | update | Updates an inspection owner in SafetyCulture. |

### Inspection Site

| Action | Operation | Description |
| --- | --- | --- |
| [Set Inspection Site](actions/set-inspection-site.md) | update | Updates an inspection site in SafetyCulture. |

### Inspection Web Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inspection Web Report Link](actions/get-inspection-web-report-link.md) | read | Retrieves an inspection web report link from SafetyCulture. |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issue](actions/create-issue.md) | create | Creates a new issue in SafetyCulture. |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from SafetyCulture. |
| [List Issues](actions/list-issues.md) | read | Retrieves issues from SafetyCulture. |

### Issue Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment to Issue Timeline](actions/add-comment-to-issue-timeline.md) | create | Creates an issue timeline comment in SafetyCulture. |

### Issue Status

| Action | Operation | Description |
| --- | --- | --- |
| [Update Issue Status](actions/update-issue-status.md) | update | Updates an issue status in SafetyCulture. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template from SafetyCulture. |
| [Get Template by Inspection](actions/get-template-by-inspection.md) | read | Retrieves a template by inspection in SafetyCulture. |
| [Search Modified Templates](actions/search-modified-templates.md) | read | Finds modified templates in SafetyCulture. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in SafetyCulture. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from SafetyCulture. |

