# <img src="https://images.mindcloud.co/apps/icons/virtually_1775060535945.png" alt="Virtually logo" width="28" height="28"> Virtually: Universal API

Manage members, events, and attendance with Virtually

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/virtually/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tryvirtually.com/
- **Vendor API docs:** https://app.tryvirtually.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization](actions/get-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/virtually/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Action

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action](actions/create-action.md) | create | Creates a new action in Virtually. |
| [Delete Action](actions/delete-action.md) | delete | Deletes an existing action from Virtually. |
| [Get Action](actions/get-action.md) | read | Retrieves an action from your Virtually workspace. |
| [List Actions](actions/list-actions.md) | read | Retrieves actions from your Virtually workspace. |
| [Update Action](actions/update-action.md) | update | Updates an existing action in Virtually. |

### Activity Feed Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Feed Entries](actions/list-activity-feed-entries.md) | read | Retrieves activity feed entries from Virtually. |

### Attendance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Member Attendance](actions/get-member-attendance.md) | read | Retrieves a member's attendance from Virtually. |

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Automation](actions/create-automation.md) | create | Creates a new automation in Virtually. |
| [Delete Automation](actions/delete-automation.md) | delete | Deletes an existing automation from Virtually. |
| [Get Automation](actions/get-automation.md) | read | Retrieves an automation from your Virtually workspace. |
| [List Automations](actions/list-automations.md) | read | Retrieves automations from your Virtually workspace. |
| [Update Automation](actions/update-automation.md) | update | Updates an existing automation in Virtually. |

### Custom Data Key

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Data Keys](actions/list-custom-data-keys.md) | read | Retrieves custom data event keys from Virtually. |

### Custom Data Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Data Record](actions/create-custom-data-record.md) | create | Creates a new custom data record in Virtually. |
| [List Custom Data Records](actions/list-custom-data-records.md) | read | Retrieves custom data records from Virtually. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create | Creates a new member in Virtually. |
| [Delete Member](actions/delete-member.md) | delete | Deletes an existing member from Virtually. |
| [Get Member](actions/get-member.md) | read | Retrieves a member from your Virtually workspace. |
| [List Members](actions/list-members.md) | read | Retrieves members from your Virtually workspace. |
| [Update Member](actions/update-member.md) | update | Updates an existing member in Virtually. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from your Virtually workspace. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from your Virtually workspace. |

### Report Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report Summary](actions/get-report-summary.md) | read | Retrieves a report summary from Virtually. |

### Sender Profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Sender Profiles](actions/list-sender-profiles.md) | read | Retrieves sender profiles for a platform from Virtually. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Member Tags](actions/list-member-tags.md) | read | Retrieves member tags from your Virtually workspace. |
| [Upsert Tags](actions/upsert-tags.md) | update | Creates or updates tags in Virtually. |

### Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Create Trigger](actions/create-trigger.md) | create | Creates a new trigger in Virtually. |
| [Delete Trigger](actions/delete-trigger.md) | delete | Deletes an existing trigger from Virtually. |
| [Get Trigger](actions/get-trigger.md) | read | Retrieves a trigger from your Virtually workspace. |
| [List Triggers](actions/list-triggers.md) | read | Retrieves triggers from your Virtually workspace. |
| [Update Trigger](actions/update-trigger.md) | update | Updates an existing trigger in Virtually. |

