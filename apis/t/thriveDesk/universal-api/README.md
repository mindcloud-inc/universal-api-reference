# <img src="https://images.mindcloud.co/apps/icons/thrivedesk-icon_1776704190550.png" alt="ThriveDesk logo" width="28" height="28"> ThriveDesk: Universal API

ThriveDesk is an AI helpdesk platform for shared inboxes, customer conversations, live chat assistants, knowledge bases, contacts, and billing/account data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/thriveDesk/latest
- **Actions:** 143
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.thrivedesk.com
- **Vendor API docs:** https://developer.thrivedesk.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (143)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Access Token](actions/delete-access-token.md) | delete |  |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company API Key](actions/create-company-api-key.md) | create |  |
| [List Company API Keys](actions/list-company-api-keys.md) | read |  |

### Api Root

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Root](actions/get-api-root.md) | read |  |

### Api Version

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Version](actions/get-api-version.md) | read |  |

### App

| Action | Operation | Description |
| --- | --- | --- |
| [List Apps](actions/list-apps.md) | read |  |

### App Installation

| Action | Operation | Description |
| --- | --- | --- |
| [Install App](actions/install-app.md) | create |  |

### Assistant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assistant](actions/create-assistant.md) | create |  |
| [Delete Assistant](actions/delete-assistant.md) | delete |  |
| [List Assistants](actions/list-assistants.md) | read |  |
| [Update Assistant](actions/update-assistant.md) | update |  |

### Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Automation](actions/create-inbox-automation.md) | create |  |
| [Delete Inbox Automation](actions/delete-inbox-automation.md) | delete |  |
| [Get Inbox Automation](actions/get-inbox-automation.md) | read |  |
| [List Inbox Automations](actions/list-inbox-automations.md) | read |  |
| [Update Inbox Automation](actions/update-inbox-automation.md) | update |  |

### Billing Feature

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Features](actions/get-billing-features.md) | read |  |

### Billing Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Billing Plan](actions/get-current-billing-plan.md) | read |  |

### Billing Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Receipts](actions/list-billing-receipts.md) | read |  |

### Community

| Action | Operation | Description |
| --- | --- | --- |
| [Create Community](actions/create-community.md) | create |  |
| [Delete Community](actions/delete-community.md) | delete |  |
| [Get Community](actions/get-community.md) | read |  |
| [List Communities](actions/list-communities.md) | read |  |
| [Update Community](actions/update-community.md) | update |  |

### Community Access

| Action | Operation | Description |
| --- | --- | --- |
| [Get Community Access](actions/get-community-access.md) | read |  |

### Company Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Settings](actions/get-company-settings.md) | read |  |
| [Update Company Settings](actions/update-company-settings.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Delete Inbox Conversations](actions/batch-delete-inbox-conversations.md) | delete |  |
| [Batch Force Delete Inbox Conversations](actions/batch-force-delete-inbox-conversations.md) | delete |  |
| [Batch Restore Inbox Conversations](actions/batch-restore-inbox-conversations.md) | update |  |
| [Batch Update Inbox Conversations](actions/batch-update-inbox-conversations.md) | update |  |
| [Create Inbox Conversation](actions/create-inbox-conversation.md) | create |  |
| [Delete Conversation](actions/delete-conversation.md) | delete |  |
| [Force Delete Conversation](actions/force-delete-conversation.md) | delete |  |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [Get Next Conversation](actions/get-next-conversation.md) | read |  |
| [Get Previous Conversation](actions/get-previous-conversation.md) | read |  |
| [List Contact Conversations](actions/list-contact-conversations.md) | read |  |
| [List My Conversations](actions/list-my-conversations.md) | read |  |
| [Merge Conversation](actions/merge-conversation.md) | update |  |
| [Move Conversation](actions/move-conversation.md) | update |  |
| [Restore Conversation](actions/restore-conversation.md) | update |  |
| [Save New Conversation](actions/save-new-conversation.md) | create |  |
| [Update Conversation](actions/update-conversation.md) | update |  |
| [Update Conversation Priority](actions/update-conversation-priority.md) | update |  |
| [Update New Conversation](actions/update-new-conversation.md) | update |  |

### Conversation Draft

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Draft](actions/create-conversation-draft.md) | create |  |
| [Delete Conversation Draft](actions/delete-conversation-draft.md) | delete |  |
| [Take Over Conversation Draft](actions/take-over-conversation-draft.md) | update |  |

### Conversation Event

| Action | Operation | Description |
| --- | --- | --- |
| [Retry Conversation Event](actions/retry-conversation-event.md) | update |  |

### Conversation Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation Note](actions/create-conversation-note.md) | create |  |

### Conversation Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Reply To Conversation](actions/reply-to-conversation.md) | create |  |
| [Reply To Customer Conversation](actions/reply-to-customer-conversation.md) | create |  |

### Conversation Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation Tags](actions/add-conversation-tags.md) | create |  |
| [Remove Conversation Tags](actions/remove-conversation-tags.md) | delete |  |

### Customer Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Conversation](actions/get-customer-conversation.md) | read |  |
| [List Customer Conversations](actions/list-customer-conversations.md) | read |  |

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Settings](actions/create-inbox-settings.md) | create |  |
| [Delete Inbox Settings](actions/delete-inbox-settings.md) | delete |  |
| [Get Inbox](actions/get-inbox.md) | read |  |
| [List Inboxes](actions/list-inboxes.md) | read |  |
| [Update Inbox Settings](actions/update-inbox-settings.md) | update |  |

### Inbox Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox Alias](actions/create-inbox-alias.md) | create |  |
| [Delete Inbox Alias](actions/delete-inbox-alias.md) | delete |  |
| [List Inbox Aliases](actions/list-inbox-aliases.md) | read |  |
| [Mark Inbox Alias Primary](actions/mark-inbox-alias-primary.md) | update |  |
| [Send Inbox Alias Verification Code](actions/send-inbox-alias-verification-code.md) | create |  |
| [Validate Inbox Alias](actions/validate-inbox-alias.md) | read |  |
| [Verify Inbox Alias Code](actions/verify-inbox-alias-code.md) | update |  |

### Inbox Alias Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbox Alias Connection](actions/get-inbox-alias-connection.md) | read |  |

### Inbox Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Inbox Connection](actions/delete-inbox-connection.md) | delete |  |
| [Get Inbox Connection](actions/get-inbox-connection.md) | read |  |
| [Send Inbox Connection](actions/send-inbox-connection.md) | create |  |
| [Test Inbox Connection](actions/test-inbox-connection.md) | read |  |
| [Validate Inbox Connection](actions/validate-inbox-connection.md) | read |  |
| [Verify Inbox Connection](actions/verify-inbox-connection.md) | update |  |

### Inbox Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Update Inbox Permissions](actions/update-inbox-permissions.md) | update |  |

### Installed App

| Action | Operation | Description |
| --- | --- | --- |
| [List Installed Apps](actions/list-installed-apps.md) | read |  |

### Invitation Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invitation Organization](actions/get-invitation-organization.md) | read |  |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create |  |
| [Delete Knowledge Base](actions/delete-knowledge-base.md) | delete |  |
| [Get Knowledge Base](actions/get-knowledge-base.md) | read |  |
| [List Knowledge Bases](actions/list-knowledge-bases.md) | read |  |
| [Update Knowledge Base](actions/update-knowledge-base.md) | update |  |

### Knowledge Base Access

| Action | Operation | Description |
| --- | --- | --- |
| [Get Knowledge Base Access](actions/get-knowledge-base-access.md) | read |  |

### Knowledge Base User

| Action | Operation | Description |
| --- | --- | --- |
| [Add Knowledge Base User](actions/add-knowledge-base-user.md) | create |  |
| [List Knowledge Base Users](actions/list-knowledge-base-users.md) | read |  |

### Login Session

| Action | Operation | Description |
| --- | --- | --- |
| [List User Login Sessions](actions/list-user-login-sessions.md) | read |  |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Live Chat Notifications](actions/list-live-chat-notifications.md) | read |  |
| [List Notifications](actions/list-notifications.md) | read |  |
| [Mark Live Chat Notification Read](actions/mark-live-chat-notification-read.md) | update |  |
| [Mark Notification Read](actions/mark-notification-read.md) | update |  |
| [Mark Notifications Read](actions/mark-notifications-read.md) | update |  |

### Notification Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Update Notification Preferences](actions/update-notification-preferences.md) | update |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization](actions/create-organization.md) | create |  |
| [Delete Organization](actions/delete-organization.md) | delete |  |
| [Switch Organization](actions/switch-organization.md) | update |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Team Conversation Report](actions/get-agent-team-conversation-report.md) | read |  |
| [Get Agent Team Productivity Report](actions/get-agent-team-productivity-report.md) | read |  |
| [Get Agents Report](actions/get-agents-report.md) | read |  |
| [Get Conversations Report](actions/get-conversations-report.md) | read |  |
| [Get Happiness Report](actions/get-happiness-report.md) | read |  |
| [Get Inbox Reports](actions/get-inbox-reports.md) | read |  |
| [Get Productivity Report](actions/get-productivity-report.md) | read |  |
| [List Recent Rating Report](actions/list-recent-rating-report.md) | read |  |

### Satisfaction Rating Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Reset Inbox Satisfaction Ratings](actions/reset-inbox-satisfaction-ratings.md) | update |  |
| [Update Inbox Satisfaction Ratings](actions/update-inbox-satisfaction-ratings.md) | update |  |

### Saved Reply

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saved Reply](actions/create-saved-reply.md) | create |  |
| [Delete Saved Reply](actions/delete-saved-reply.md) | delete |  |
| [List Inbox Saved Replies](actions/list-inbox-saved-replies.md) | read |  |
| [List Saved Replies](actions/list-saved-replies.md) | read |  |
| [Update Saved Reply](actions/update-saved-reply.md) | update |  |
| [Use Saved Reply](actions/use-saved-reply.md) | update |  |

### Saved Reply Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Saved Reply Folder](actions/delete-saved-reply-folder.md) | delete |  |
| [Update Saved Reply Folder](actions/update-saved-reply-folder.md) | update |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Settings Tags](actions/bulk-delete-settings-tags.md) | delete |  |
| [Bulk Update Settings Tags](actions/bulk-update-settings-tags.md) | update |  |
| [Create Settings Tag](actions/create-settings-tag.md) | create |  |
| [Delete Settings Tag](actions/delete-settings-tag.md) | delete |  |
| [List Inbox Tags](actions/list-inbox-tags.md) | read |  |
| [List Settings Tags](actions/list-settings-tags.md) | read |  |
| [Merge Settings Tags](actions/merge-settings-tags.md) | update |  |
| [Update Settings Tag](actions/update-settings-tag.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Settings User](actions/delete-settings-user.md) | delete |  |
| [Get Settings User](actions/get-settings-user.md) | read |  |
| [List Settings Users](actions/list-settings-users.md) | read |  |
| [Remove Settings User](actions/remove-settings-user.md) | delete |  |
| [Send User Password Reset](actions/send-user-password-reset.md) | create |  |
| [Update Settings User](actions/update-settings-user.md) | update |  |
| [Validate Settings User](actions/validate-settings-user.md) | read |  |

### User Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Accept User Invitation](actions/accept-user-invitation.md) | create |  |
| [Cancel User Invitation](actions/cancel-user-invitation.md) | delete |  |
| [Create User Invitation](actions/create-user-invitation.md) | create |  |
| [Decline User Invitation](actions/decline-user-invitation.md) | delete |  |

### User Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Permissions](actions/get-user-permissions.md) | read |  |
| [Update User Permissions](actions/update-user-permissions.md) | update |  |

### User Role

| Action | Operation | Description |
| --- | --- | --- |
| [Update User Role](actions/update-user-role.md) | update |  |

