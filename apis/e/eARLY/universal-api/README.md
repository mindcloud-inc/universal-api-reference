# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-25-154708_1774464749478.png" alt="EARLY logo" width="28" height="28"> EARLY: Universal API

Effortless time tracking app with leave management, a physical time tracker, and automatic tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eARLY/latest
- **Category:** Productivity / Project Management
- **Actions:** 48
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://early.app
- **Vendor API docs:** https://developers.early.app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Report](actions/generate-report.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/generate-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date.start": "string",
    "date.end": "string",
    "fileType": "string"
  }
}'
```

## Actions (48)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Activity](actions/archive-activity.md) | delete | Archives an activity in EARLY. |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in EARLY. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from EARLY. |
| [Unarchive Activity](actions/unarchive-activity.md) | update | Unarchives an activity in EARLY. |
| [Update Activity](actions/update-activity.md) | update | Updates an activity in EARLY. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Folder](actions/archive-folder.md) | update | Archives a folder in EARLY. |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in EARLY. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes a folder from EARLY. |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder from EARLY. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from EARLY. |
| [Unarchive Folder](actions/unarchive-folder.md) | update | Unarchives a folder in EARLY. |
| [Update Folder](actions/update-folder.md) | update | Updates a folder in EARLY. |

### Folder Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Member to Folder](actions/add-member-to-folder.md) | create | Adds a member to an EARLY folder. |
| [Get Folder Member](actions/get-folder-member.md) | read | Retrieves a folder member from EARLY. |
| [List Folder Members](actions/list-folder-members.md) | read | Retrieves members in an EARLY folder. |
| [Remove Member from Folder](actions/remove-member-from-folder.md) | delete | Removes a member from an EARLY folder. |

### Leave

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Leave](actions/approve-leave.md) | update | Approves a leave in EARLY. |
| [Create Leave](actions/create-leave.md) | create | Creates a new leave in EARLY. |
| [Create Leave for User](actions/create-leave-for-user.md) | create | Creates a leave in EARLY for a user. |
| [Delete Leave](actions/delete-leave.md) | delete | Deletes a leave from EARLY. |
| [Deny Leave](actions/deny-leave.md) | update | Denies a leave in EARLY. |
| [List Leaves](actions/list-leaves.md) | read | Retrieves leaves from EARLY. |

### Leave Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Leave Types](actions/list-leave-types.md) | read | Retrieves leave types from EARLY. |

### Mention

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mention](actions/create-mention.md) | create | Creates a new mention in EARLY. |
| [Delete Mention](actions/delete-mention.md) | delete | Deletes a mention from EARLY. |
| [Update Mention](actions/update-mention.md) | update | Updates a mention in EARLY. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Report](actions/generate-report.md) | read | Generates a report in EARLY. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in EARLY. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes a tag from EARLY. |
| [Update Tag](actions/update-tag.md) | update | Updates a tag in EARLY. |

### Tag And Mention

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags and Mentions](actions/list-tags-and-mentions.md) | read | Retrieves tags and mentions from EARLY. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Time Entry](actions/create-time-entry.md) | create | Creates a new time entry in EARLY. |
| [Delete Time Entry](actions/delete-time-entry.md) | delete | Deletes a time entry from EARLY. |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from EARLY. |
| [List Time Entries in Range](actions/list-time-entries-in-range.md) | read | Retrieves time entries from EARLY in a date range. |
| [Stop Tracking](actions/stop-tracking.md) | create | Stops the current tracking session in EARLY. |
| [Update Time Entry](actions/update-time-entry.md) | update | Updates a time entry in EARLY. |

### Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Tracking](actions/cancel-tracking.md) | delete | Cancels the current tracking session in EARLY. |
| [Get Current Tracking](actions/get-current-tracking.md) | read | Retrieves the current tracking session from EARLY. |
| [Start Tracking](actions/start-tracking.md) | create | Starts time tracking in EARLY for an activity. |
| [Update Tracking](actions/update-tracking.md) | update | Updates the current tracking session in EARLY. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from EARLY. |
| [List Users](actions/list-users.md) | read | Retrieves users from EARLY. |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [List available Webhook Events](actions/list-available-webhook-events.md) | read | Retrieves available webhook events from EARLY. |

### Webhook Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create | Creates a webhook subscription in EARLY. |
| [Delete Webhook Subscription](actions/delete-webhook-subscription.md) | delete | Deletes a webhook subscription from EARLY. |
| [Delete Webhook Subscriptions for User](actions/delete-webhook-subscriptions-for-user.md) | delete | Deletes webhook subscriptions in EARLY for a user. |
| [List Webhook Subscriptions](actions/list-webhook-subscriptions.md) | read | Retrieves webhook subscriptions from EARLY. |

