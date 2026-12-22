# <img src="https://images.mindcloud.co/apps/icons/nextcloud-ocs-icon_1776773268540.png" alt="Next Cloud OCS logo" width="28" height="28"> Next Cloud OCS: Universal API

Access Nextcloud Open Collaboration Services (OCS) endpoints for capabilities, sharing, sharee lookup, user preferences, user status, recommendations, and other tenant APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nextCloudOCS/latest
- **Category:** Content & Files / Storage
- **Actions:** 383
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nextcloud.com
- **Vendor API docs:** https://docs.nextcloud.com/server/latest/developer_manual/client_apis/OCS/ocs-api-overview.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Capabilities](actions/get-capabilities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextCloudOCS/actions/get-capabilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (383)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity](actions/list-activity.md) | read | Retrieves activity from Next Cloud OCS. |
| [List Activity By Filter](actions/list-activity-by-filter.md) | read | Retrieves activity by filter from Next Cloud OCS. |

### Activity Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Filters](actions/list-activity-filters.md) | read | Retrieves activity filters from Next Cloud OCS. |

### Admin Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Create Admin Notification](actions/create-admin-notification.md) | create | Creates an new admin notification in Next Cloud OCS. |

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Disable App](actions/disable-app.md) | update | Disables an app in Next Cloud OCS. |
| [Enable App](actions/enable-app.md) | update | Enables an app in Next Cloud OCS. |
| [List Apps](actions/list-apps.md) | read | Retrieves apps from Next Cloud OCS. |

### App Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Info](actions/get-app-info.md) | read | Retrieves app details from Next Cloud OCS. |

### Autocomplete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Core Autocomplete](actions/search-core-autocomplete.md) | read | Finds core autocomplete in Next Cloud OCS. |

### Backup Status

| Action | Operation | Description |
| --- | --- | --- |
| [Restore Backup Status](actions/restore-backup-status.md) | delete | Restores a backup status in Next Cloud OCS. |

### Capabilities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Capabilities](actions/get-capabilities.md) | read | Retrieves capabilities from Next Cloud OCS. |

### Contact Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import Contacts File](actions/import-contacts-file.md) | create | Imports a contacts file into Next Cloud OCS. |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Next Cloud OCS. |

### Direct Download Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Direct Download Link](actions/create-direct-download-link.md) | create | Creates a new direct download link in Next Cloud OCS. |

### Direct Editing Capabilities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Direct Editing Capabilities](actions/get-direct-editing-capabilities.md) | read | Retrieves direct editing capabilities from Next Cloud OCS. |

### Direct Editing File

| Action | Operation | Description |
| --- | --- | --- |
| [Create Direct Editing File](actions/create-direct-editing-file.md) | create | Creates a new direct editing file in Next Cloud OCS. |
| [Open Direct Editing File](actions/open-direct-editing-file.md) | create | Opens a direct editing file in Next Cloud OCS. |

### Editable User Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Editable User Fields](actions/list-editable-user-fields.md) | read | Retrieves editable user fields from Next Cloud OCS. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create | Creates a new group in Next Cloud OCS. |
| [Delete Group](actions/delete-group.md) | delete | Deletes a group from Next Cloud OCS. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from Next Cloud OCS. |

### Group Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group Members](actions/get-group-members.md) | read | Retrieves group members from Next Cloud OCS. |

### Inherited Share

| Action | Operation | Description |
| --- | --- | --- |
| [List Inherited Shares](actions/list-inherited-shares.md) | read | Retrieves inherited shares from Next Cloud OCS. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Delete All Notifications](actions/delete-all-notifications.md) | delete | Deletes all notifications from Next Cloud OCS. |
| [Delete Notification](actions/delete-notification.md) | delete | Deletes a notification from Next Cloud OCS. |
| [Get Notification](actions/get-notification.md) | read | Retrieves notification from Next Cloud OCS. |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Next Cloud OCS. |

### Notification Existence

| Action | Operation | Description |
| --- | --- | --- |
| [Check Notifications Exist](actions/check-notifications-exist.md) | read | Checks whether notifications exist in Next Cloud OCS. |

### Out Of Office

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Out Of Office](actions/clear-out-of-office.md) | delete | Clears out-of-office settings in Next Cloud OCS. |
| [Get Current Out Of Office](actions/get-current-out-of-office.md) | read | Retrieves current out-of-office settings from Next Cloud OCS. |
| [Get Upcoming Out Of Office](actions/get-upcoming-out-of-office.md) | read | Retrieves upcoming out-of-office settings from Next Cloud OCS. |
| [Update Out Of Office](actions/update-out-of-office.md) | update | Updates out-of-office settings in Next Cloud OCS. |

### Path Share

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shares For Path](actions/get-shares-for-path.md) | read | Retrieves shares for a path from Next Cloud OCS. |

### Pending Remote Share

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Pending Remote Share](actions/accept-pending-remote-share.md) | update | Accepts a pending remote share in Next Cloud OCS. |
| [Decline Pending Remote Share](actions/decline-pending-remote-share.md) | delete | Declines a pending remote share in Next Cloud OCS. |
| [List Pending Remote Shares](actions/list-pending-remote-shares.md) | read | Retrieves pending remote shares from Next Cloud OCS. |

### Pending Share

| Action | Operation | Description |
| --- | --- | --- |
| [List Pending Shares](actions/list-pending-shares.md) | read | Retrieves pending shares from Next Cloud OCS. |

### Predefined Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Predefined Statuses](actions/list-predefined-statuses.md) | read | Retrieves predefined statuses from Next Cloud OCS. |

### Push Device

| Action | Operation | Description |
| --- | --- | --- |
| [Register Push Device](actions/register-push-device.md) | create | Registers a push device in Next Cloud OCS. |
| [Unregister Push Device](actions/unregister-push-device.md) | delete | Unregisters a push device from Next Cloud OCS. |

### Recommendation

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Recommendations](actions/get-all-recommendations.md) | read | Retrieves all recommendations from Next Cloud OCS. |
| [Get Recommendations](actions/get-recommendations.md) | read | Retrieves recommendations from Next Cloud OCS. |

### Recommended Sharee

| Action | Operation | Description |
| --- | --- | --- |
| [List Sharee Recommendations](actions/list-sharee-recommendations.md) | read | Retrieves sharee recommendations from Next Cloud OCS. |

### Remote Share

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Remote Share](actions/delete-remote-share.md) | delete | Deletes a remote share from Next Cloud OCS. |
| [Get Remote Share](actions/get-remote-share.md) | read | Retrieves remote share details from Next Cloud OCS. |
| [List Remote Shares](actions/list-remote-shares.md) | read | Retrieves remote shares from Next Cloud OCS. |

### Richdocuments Document Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Richdocuments Document Link](actions/create-richdocuments-document-link.md) | create | Creates a new richdocuments document link in Next Cloud OCS. |

### Richdocuments Share Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Richdocuments Share Link](actions/create-richdocuments-share-link.md) | create | Creates a new richdocuments share link in Next Cloud OCS. |

### Share

| Action | Operation | Description |
| --- | --- | --- |
| [Create Share](actions/create-share.md) | create | Creates a new share in Next Cloud OCS. |
| [Delete Share](actions/delete-share.md) | delete | Deletes a share from Next Cloud OCS. |
| [Get Share](actions/get-share.md) | read | Retrieves share details from Next Cloud OCS. |
| [List Shares](actions/list-shares.md) | read | Retrieves shares from Next Cloud OCS. |
| [Update Share](actions/update-share.md) | update | Updates a share in Next Cloud OCS. |

### Share Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Share Email](actions/send-share-email.md) | create | Sends a share email in Next Cloud OCS. |

### Sharee

| Action | Operation | Description |
| --- | --- | --- |
| [Search Sharees](actions/search-sharees.md) | read | Finds sharees in Next Cloud OCS. |

### Status Message

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Status Message](actions/clear-status-message.md) | delete | Clears a status message in Next Cloud OCS. |
| [Set Custom Status Message](actions/set-custom-status-message.md) | update | Sets custom status message in Next Cloud OCS. |

### Subadmin Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add User Subadmin](actions/add-user-subadmin.md) | create | Adds a user subadmin in Next Cloud OCS. |
| [List User Subadmins](actions/list-user-subadmins.md) | read | Retrieves user subadmins from Next Cloud OCS. |
| [Remove User Subadmin](actions/remove-user-subadmin.md) | delete | Removes a user subadmin from Next Cloud OCS. |

### Talk Avatar

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Talk Conversation Avatar](actions/delete-talk-conversation-avatar.md) | delete | Deletes a talk conversation avatar from Next Cloud OCS. |
| [Get Dark Talk Conversation Avatar](actions/get-dark-talk-conversation-avatar.md) | read | Retrieves the dark talk conversation avatar from Next Cloud OCS. |
| [Get Dark Talk Proxy User Avatar](actions/get-dark-talk-proxy-user-avatar.md) | read | Retrieves the dark talk proxy user avatar from Next Cloud OCS. |
| [Get Talk Conversation Avatar](actions/get-talk-conversation-avatar.md) | read | Retrieves talk conversation avatar from Next Cloud OCS. |
| [Get Talk Proxy User Avatar](actions/get-talk-proxy-user-avatar.md) | read | Retrieves talk proxy user avatar from Next Cloud OCS. |
| [Set Talk Conversation Emoji Avatar](actions/set-talk-conversation-emoji-avatar.md) | update | Sets a talk conversation emoji avatar in Next Cloud OCS. |
| [Upload Talk Conversation Avatar](actions/upload-talk-conversation-avatar.md) | update | Uploads a talk conversation avatar to Next Cloud OCS. |

### Talk Bot

| Action | Operation | Description |
| --- | --- | --- |
| [Disable Talk Bot](actions/disable-talk-bot.md) | update | Disables a talk bot in Next Cloud OCS. |
| [Enable Talk Bot](actions/enable-talk-bot.md) | update | Enables a talk bot in Next Cloud OCS. |
| [List Talk Bots](actions/list-talk-bots.md) | read | Retrieves talk bots from Next Cloud OCS. |
| [List Talk Bots Admin](actions/list-talk-bots-admin.md) | read | Retrieves talk bots admin from Next Cloud OCS. |

### Talk Bot Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Talk Bot Message](actions/send-talk-bot-message.md) | create | Sends a talk bot message in Next Cloud OCS. |

### Talk Bot Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Add Talk Bot Reaction](actions/add-talk-bot-reaction.md) | create | Adds a talk bot reaction in Next Cloud OCS. |
| [Delete Talk Bot Reaction](actions/delete-talk-bot-reaction.md) | delete | Deletes a talk bot reaction from Next Cloud OCS. |

### Talk Breakout Assistance

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Talk Breakout Assistance](actions/cancel-talk-breakout-assistance.md) | delete | Cancels a talk breakout assistance in Next Cloud OCS. |
| [Request Talk Breakout Assistance](actions/request-talk-breakout-assistance.md) | create | Requests a talk breakout assistance from Next Cloud OCS. |

### Talk Breakout Attendee

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Talk Breakout Attendees](actions/assign-talk-breakout-attendees.md) | update | Assigns attendees to talk breakout rooms in Next Cloud OCS. |

### Talk Breakout Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Broadcast To Talk Breakout Rooms](actions/broadcast-to-talk-breakout-rooms.md) | create | Broadcasts to talk breakout rooms in Next Cloud OCS. |

### Talk Breakout Room

| Action | Operation | Description |
| --- | --- | --- |
| [Configure Talk Breakout Rooms](actions/configure-talk-breakout-rooms.md) | create | Configures talk breakout rooms in Next Cloud OCS. |
| [List Talk Breakout Rooms](actions/list-talk-breakout-rooms.md) | read | Retrieves talk breakout rooms from Next Cloud OCS. |
| [Remove Talk Breakout Rooms](actions/remove-talk-breakout-rooms.md) | delete | Removes talk breakout rooms from Next Cloud OCS. |
| [Start Talk Breakout Rooms](actions/start-talk-breakout-rooms.md) | create | Starts talk breakout rooms in Next Cloud OCS. |
| [Stop Talk Breakout Rooms](actions/stop-talk-breakout-rooms.md) | delete | Stops talk breakout rooms in Next Cloud OCS. |
| [Switch Talk Breakout Room](actions/switch-talk-breakout-room.md) | update | Switches talk breakout rooms in Next Cloud OCS. |

### Talk Call

| Action | Operation | Description |
| --- | --- | --- |
| [Join Talk Call](actions/join-talk-call.md) | create | Joins a talk call in Next Cloud OCS. |
| [Leave Talk Call](actions/leave-talk-call.md) | delete | Leaves a talk call in Next Cloud OCS. |
| [Ring Talk Call Attendee](actions/ring-talk-call-attendee.md) | create | Rings a talk call attendee in Next Cloud OCS. |
| [Start Talk Dial Out](actions/start-talk-dial-out.md) | create | Starts a talk dial-out in Next Cloud OCS. |
| [Update Talk Call Flags](actions/update-talk-call-flags.md) | update | Updates talk call flags in Next Cloud OCS. |

### Talk Call Participant

| Action | Operation | Description |
| --- | --- | --- |
| [List Talk Call Participants](actions/list-talk-call-participants.md) | read | Retrieves talk call participants from Next Cloud OCS. |

### Talk Capabilities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Talk Conversation Capabilities](actions/get-talk-conversation-capabilities.md) | read | Retrieves talk conversation capabilities from Next Cloud OCS. |

### Talk Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Allow Talk Guests](actions/allow-talk-guests.md) | update | Allows talk guests in Next Cloud OCS. |
| [Create Talk Conversation](actions/create-talk-conversation.md) | create | Creates a new talk conversation in Next Cloud OCS. |
| [Delete Talk Conversation](actions/delete-talk-conversation.md) | delete | Deletes a talk conversation from Next Cloud OCS. |
| [Disallow Talk Guests](actions/disallow-talk-guests.md) | update | Disallows talk guests in Next Cloud OCS. |
| [Favorite Talk Conversation](actions/favorite-talk-conversation.md) | update | Marks a talk conversation as favorite in Next Cloud OCS. |
| [Get Talk Conversation](actions/get-talk-conversation.md) | read | Retrieves talk conversation from Next Cloud OCS. |
| [Get Talk Note To Self Conversation](actions/get-talk-note-to-self-conversation.md) | read | Retrieves talk note-to-self conversation from Next Cloud OCS. |
| [List Open Talk Conversations](actions/list-open-talk-conversations.md) | read | Retrieves open talk conversations from Next Cloud OCS. |
| [List Talk Conversations](actions/list-talk-conversations.md) | read | Retrieves talk conversations from Next Cloud OCS. |
| [Rename Talk Conversation](actions/rename-talk-conversation.md) | update | Renames a talk conversation in Next Cloud OCS. |
| [Set Talk Call Notification Level](actions/set-talk-call-notification-level.md) | update | Sets a talk call notification level in Next Cloud OCS. |
| [Set Talk Conversation Description](actions/set-talk-conversation-description.md) | update | Sets a talk conversation description in Next Cloud OCS. |
| [Set Talk Listable Scope](actions/set-talk-listable-scope.md) | update | Sets a talk listable scope in Next Cloud OCS. |
| [Set Talk Mention Permissions](actions/set-talk-mention-permissions.md) | update | Sets talk mention permissions in Next Cloud OCS. |
| [Set Talk Message Expiration](actions/set-talk-message-expiration.md) | update | Sets a talk message expiration in Next Cloud OCS. |
| [Set Talk Notification Level](actions/set-talk-notification-level.md) | update | Sets a talk notification level in Next Cloud OCS. |
| [Set Talk Password](actions/set-talk-password.md) | update | Sets a talk password in Next Cloud OCS. |
| [Set Talk Permissions](actions/set-talk-permissions.md) | update | Sets talk permissions in Next Cloud OCS. |
| [Set Talk Read Only](actions/set-talk-read-only.md) | update | Sets talk read-only mode in Next Cloud OCS. |
| [Set Talk Recording Consent](actions/set-talk-recording-consent.md) | update | Sets a talk recording consent in Next Cloud OCS. |
| [Unfavorite Talk Conversation](actions/unfavorite-talk-conversation.md) | update | Removes a talk conversation from favorites in Next Cloud OCS. |

### Talk Dial In

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Talk Dial In](actions/verify-talk-dial-in.md) | read | Verifies talk dial-in details in Next Cloud OCS. |

### Talk Dial Out

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Rejected Talk Dial Out](actions/clear-rejected-talk-dial-out.md) | delete | Clears a rejected talk dial-out in Next Cloud OCS. |
| [Verify Talk Dial Out](actions/verify-talk-dial-out.md) | read | Verifies talk dial-out details in Next Cloud OCS. |

### Talk File Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Talk File Integration](actions/get-talk-file-integration.md) | read | Retrieves talk file integration from Next Cloud OCS. |

### Talk Guest

| Action | Operation | Description |
| --- | --- | --- |
| [Set Talk Guest Name](actions/set-talk-guest-name.md) | update | Sets a talk guest name in Next Cloud OCS. |

### Talk Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Resend Talk Invitations](actions/resend-talk-invitations.md) | create | Resends talk invitations in Next Cloud OCS. |

### Talk Mention

| Action | Operation | Description |
| --- | --- | --- |
| [List Talk Mentions](actions/list-talk-mentions.md) | read | Retrieves talk mentions from Next Cloud OCS. |

### Talk Message

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Talk Chat History](actions/clear-talk-chat-history.md) | delete | Clears a talk chat history in Next Cloud OCS. |
| [Delete Talk Chat Message](actions/delete-talk-chat-message.md) | delete | Deletes a talk chat message from Next Cloud OCS. |
| [Edit Talk Chat Message](actions/edit-talk-chat-message.md) | update | Edits a talk chat message in Next Cloud OCS. |
| [Get Talk Chat Message Context](actions/get-talk-chat-message-context.md) | read | Retrieves talk chat message context from Next Cloud OCS. |
| [List Talk Chat Messages](actions/list-talk-chat-messages.md) | read | Retrieves talk chat messages from Next Cloud OCS. |
| [Mark Talk Chat Read](actions/mark-talk-chat-read.md) | update | Marks talk chat as read in Next Cloud OCS. |
| [Mark Talk Chat Unread](actions/mark-talk-chat-unread.md) | update | Marks talk chat as unread in Next Cloud OCS. |
| [Send Talk Chat Message](actions/send-talk-chat-message.md) | create | Sends a talk chat message in Next Cloud OCS. |
| [Share File To Talk Chat](actions/share-file-to-talk-chat.md) | create | Shares a file to talk chat in Next Cloud OCS. |

### Talk Participant

| Action | Operation | Description |
| --- | --- | --- |
| [Add Active Talk Participant](actions/add-active-talk-participant.md) | create | Adds an active talk participant in Next Cloud OCS. |
| [Add Talk Participant](actions/add-talk-participant.md) | create | Adds a talk participant in Next Cloud OCS. |
| [Demote Talk Moderator](actions/demote-talk-moderator.md) | update | Demotes a talk moderator in Next Cloud OCS. |
| [Get Talk Dial In Participant](actions/get-talk-dial-in-participant.md) | read | Retrieves talk dial-in participant from Next Cloud OCS. |
| [Leave Talk Conversation](actions/leave-talk-conversation.md) | delete | Leaves a talk conversation in Next Cloud OCS. |
| [List Talk Breakout Participants](actions/list-talk-breakout-participants.md) | read | Retrieves talk breakout participants from Next Cloud OCS. |
| [List Talk Participants](actions/list-talk-participants.md) | read | Retrieves talk participants from Next Cloud OCS. |
| [Promote Talk Moderator](actions/promote-talk-moderator.md) | update | Promotes a talk moderator in Next Cloud OCS. |
| [Remove Active Talk Participant](actions/remove-active-talk-participant.md) | delete | Removes an active talk participant from Next Cloud OCS. |
| [Remove Talk Attendee](actions/remove-talk-attendee.md) | delete | Removes a talk attendee from Next Cloud OCS. |
| [Set All Talk Attendee Permissions](actions/set-all-talk-attendee-permissions.md) | update | Sets all talk attendee permissions in Next Cloud OCS. |
| [Set Talk Attendee Permissions](actions/set-talk-attendee-permissions.md) | update | Sets talk attendee permissions in Next Cloud OCS. |
| [Set Talk Participant State](actions/set-talk-participant-state.md) | update | Sets a talk participant state in Next Cloud OCS. |

### Talk Poll

| Action | Operation | Description |
| --- | --- | --- |
| [Create Talk Poll](actions/create-talk-poll.md) | create | Creates a new talk poll in Next Cloud OCS. |
| [Delete Talk Poll](actions/delete-talk-poll.md) | delete | Deletes a talk poll from Next Cloud OCS. |
| [Get Talk Poll](actions/get-talk-poll.md) | read | Retrieves talk poll from Next Cloud OCS. |
| [Update Talk Draft Poll](actions/update-talk-draft-poll.md) | update | Updates a talk draft poll in Next Cloud OCS. |
| [Vote Talk Poll](actions/vote-talk-poll.md) | update | Votes on a talk poll in Next Cloud OCS. |

### Talk Public Share Auth

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate Talk Public Share](actions/authenticate-talk-public-share.md) | create | Authenticates a talk public share in Next Cloud OCS. |

### Talk Public Share Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Talk Public Share Integration](actions/get-talk-public-share-integration.md) | read | Retrieves talk public share integration from Next Cloud OCS. |

### Talk Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Add Talk Message Reaction](actions/add-talk-message-reaction.md) | create | Adds a talk message reaction in Next Cloud OCS. |
| [Delete Talk Message Reaction](actions/delete-talk-message-reaction.md) | delete | Deletes a talk message reaction from Next Cloud OCS. |
| [List Talk Message Reactions](actions/list-talk-message-reactions.md) | read | Retrieves talk message reactions from Next Cloud OCS. |

### Talk Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Start Talk Recording](actions/start-talk-recording.md) | create | Starts a talk recording in Next Cloud OCS. |
| [Stop Talk Recording](actions/stop-talk-recording.md) | delete | Stops a talk recording in Next Cloud OCS. |
| [Store Talk Recording](actions/store-talk-recording.md) | create | Stores a talk recording in Next Cloud OCS. |

### Talk Recording Backend

| Action | Operation | Description |
| --- | --- | --- |
| [Register Talk Recording Backend](actions/register-talk-recording-backend.md) | create | Registers a talk recording backend in Next Cloud OCS. |

### Talk Recording Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Talk Recording Notification](actions/delete-talk-recording-notification.md) | delete | Deletes a talk recording notification from Next Cloud OCS. |

### Talk Recording Share

| Action | Operation | Description |
| --- | --- | --- |
| [Share Talk Recording To Chat](actions/share-talk-recording-to-chat.md) | create | Shares talk recording to chat in Next Cloud OCS. |

### Talk Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Talk Message Reminder](actions/create-talk-message-reminder.md) | create | Creates a new talk message reminder in Next Cloud OCS. |
| [Delete Talk Message Reminder](actions/delete-talk-message-reminder.md) | delete | Deletes a talk message reminder from Next Cloud OCS. |
| [Get Talk Message Reminder](actions/get-talk-message-reminder.md) | read | Retrieves talk message reminder from Next Cloud OCS. |

### Talk Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Talk Sip Settings](actions/update-talk-sip-settings.md) | update | Updates a talk sip settings in Next Cloud OCS. |
| [Update Talk User Settings](actions/update-talk-user-settings.md) | update | Updates a talk user settings in Next Cloud OCS. |

### Talk Shared Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Talk Shared Items](actions/list-talk-shared-items.md) | read | Retrieves talk shared items from Next Cloud OCS. |
| [List Talk Shared Items Overview](actions/list-talk-shared-items-overview.md) | read | Retrieves talk shared items overview from Next Cloud OCS. |

### Talk Webinar

| Action | Operation | Description |
| --- | --- | --- |
| [Set Talk Webinar Lobby](actions/set-talk-webinar-lobby.md) | update | Sets a talk webinar lobby in Next Cloud OCS. |
| [Set Talk Webinar Sip](actions/set-talk-webinar-sip.md) | update | Sets a talk webinar sip in Next Cloud OCS. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Cloud Share](actions/accept-cloud-share.md) | update | Accepts a cloud share in Next Cloud OCS. |
| [Accept File Ownership Transfer](actions/accept-file-ownership-transfer.md) | update | Accepts a file ownership transfer in Next Cloud OCS. |
| [Accept Pending Share](actions/accept-pending-share.md) | update | Accepts a pending share in Next Cloud OCS. |
| [Activate Web Push Device](actions/activate-web-push-device.md) | update | Activates a web push device in Next Cloud OCS. |
| [Add Resource To Collaboration Collection](actions/add-resource-to-collaboration-collection.md) | create | Adds resource to collaboration collection in Next Cloud OCS. |
| [Cancel Consumer Task](actions/cancel-consumer-task.md) | update | Cancels a consumer task in Next Cloud OCS. |
| [Cancel Task Processing Task](actions/cancel-task-processing-task.md) | update | Cancels a task processing task in Next Cloud OCS. |
| [Check Text To Image Availability](actions/check-text-to-image-availability.md) | read | Checks text-to-image availability in Next Cloud OCS. |
| [Clear LDAP Wizard Mappings](actions/clear-ldap-wizard-mappings.md) | update | Clears LDAP wizard mappings in Next Cloud OCS. |
| [Confirm App Password](actions/confirm-app-password.md) | update | Confirms an app password in Next Cloud OCS. |
| [Convert File](actions/convert-file.md) | create | Converts a file in Next Cloud OCS. |
| [Copy LDAP Config](actions/copy-ldap-config.md) | create | Copies a LDAP config in Next Cloud OCS. |
| [Create Admin Notification V3](actions/create-admin-notification-v3.md) | create | Creates an new admin notification in Next Cloud OCS. |
| [Create Cloud Group V2](actions/create-cloud-group-v2.md) | create | Creates a new cloud group in Next Cloud OCS. |
| [Create Cloud Share](actions/create-cloud-share.md) | create | Creates a new cloud share in Next Cloud OCS. |
| [Create Cloud User V2](actions/create-cloud-user-v2.md) | create | Creates a new cloud user in Next Cloud OCS. |
| [Create Collaboration Resource](actions/create-collaboration-resource.md) | create | Creates a new collaboration resource in Next Cloud OCS. |
| [Create File From Template](actions/create-file-from-template.md) | create | Creates new file from template in Next Cloud OCS. |
| [Create Global Workflow](actions/create-global-workflow.md) | create | Creates a new global workflow in Next Cloud OCS. |
| [Create LDAP Config](actions/create-ldap-config.md) | create | Creates a new LDAP config in Next Cloud OCS. |
| [Create Trusted Server](actions/create-trusted-server.md) | create | Creates a new trusted server in Next Cloud OCS. |
| [Create User Workflow](actions/create-user-workflow.md) | create | Creates a new user workflow in Next Cloud OCS. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Next Cloud OCS. |
| [Decline Cloud Share](actions/decline-cloud-share.md) | update | Declines a cloud share in Next Cloud OCS. |
| [Delete App Config Value](actions/delete-app-config-value.md) | delete | Deletes an app config value from Next Cloud OCS. |
| [Delete App Password](actions/delete-app-password.md) | delete | Deletes an app password from Next Cloud OCS. |
| [Delete App Webhooks](actions/delete-app-webhooks.md) | delete | Deletes app webhooks from Next Cloud OCS. |
| [Delete Cloud Group V2](actions/delete-cloud-group-v2.md) | delete | Deletes a cloud group from Next Cloud OCS. |
| [Delete Cloud User V2](actions/delete-cloud-user-v2.md) | delete | Deletes a cloud user from Next Cloud OCS. |
| [Delete Collaboration Collection](actions/delete-collaboration-collection.md) | delete | Deletes a collaboration collection from Next Cloud OCS. |
| [Delete Consumer Task](actions/delete-consumer-task.md) | delete | Deletes a consumer task from Next Cloud OCS. |
| [Delete File Ownership Transfer](actions/delete-file-ownership-transfer.md) | delete | Deletes a file ownership transfer from Next Cloud OCS. |
| [Delete File Reminder](actions/delete-file-reminder.md) | delete | Deletes a file reminder from Next Cloud OCS. |
| [Delete Global Workflow](actions/delete-global-workflow.md) | delete | Deletes a global workflow from Next Cloud OCS. |
| [Delete LDAP Config](actions/delete-ldap-config.md) | delete | Deletes a LDAP config from Next Cloud OCS. |
| [Delete Task Processing Task](actions/delete-task-processing-task.md) | delete | Deletes a task processing task from Next Cloud OCS. |
| [Delete Text Processing Task](actions/delete-text-processing-task.md) | delete | Deletes a text processing task from Next Cloud OCS. |
| [Delete Text To Image Task](actions/delete-text-to-image-task.md) | delete | Deletes text to image task from Next Cloud OCS. |
| [Delete Theming Theme](actions/delete-theming-theme.md) | delete | Deletes a theming theme from Next Cloud OCS. |
| [Delete Trusted Server](actions/delete-trusted-server.md) | delete | Deletes a trusted server from Next Cloud OCS. |
| [Delete User Workflow](actions/delete-user-workflow.md) | delete | Deletes a user workflow from Next Cloud OCS. |
| [Delete Web Push Device](actions/delete-web-push-device.md) | delete | Deletes a web push device from Next Cloud OCS. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Next Cloud OCS. |
| [Disable Cloud App V2](actions/disable-cloud-app-v2.md) | delete | Disables a cloud app in Next Cloud OCS. |
| [Disable Cloud User V2](actions/disable-cloud-user-v2.md) | update | Disables a cloud user in Next Cloud OCS. |
| [Disable Two Factor Provider](actions/disable-two-factor-provider.md) | update | Disables a two factor provider in Next Cloud OCS. |
| [Enable Cloud App V2](actions/enable-cloud-app-v2.md) | update | Enables a cloud app in Next Cloud OCS. |
| [Enable Cloud User V2](actions/enable-cloud-user-v2.md) | update | Enables a cloud user in Next Cloud OCS. |
| [Enable Theming Theme](actions/enable-theming-theme.md) | update | Enables a theming theme in Next Cloud OCS. |
| [Enable Two Factor Provider](actions/enable-two-factor-provider.md) | update | Enables a two factor provider in Next Cloud OCS. |
| [Extract Public References](actions/extract-public-references.md) | create | Extracts public references in Next Cloud OCS. |
| [Extract References](actions/extract-references.md) | create | Extracts references in Next Cloud OCS. |
| [Get App Config Value](actions/get-app-config-value.md) | read | Retrieves app config value from Next Cloud OCS. |
| [Get App Password](actions/get-app-password.md) | read | Retrieves app password from Next Cloud OCS. |
| [Get Cloud App V2](actions/get-cloud-app-v2.md) | read | Retrieves cloud app from Next Cloud OCS. |
| [Get Cloud Capabilities V2](actions/get-cloud-capabilities-v2.md) | read | Retrieves cloud capabilities from Next Cloud OCS. |
| [Get Cloud Group V2](actions/get-cloud-group-v2.md) | read | Retrieves cloud group from Next Cloud OCS. |
| [Get Cloud Shared Secret](actions/get-cloud-shared-secret.md) | read | Retrieves cloud shared secret from Next Cloud OCS. |
| [Get Cloud User V2](actions/get-cloud-user-v2.md) | read | Retrieves cloud user from Next Cloud OCS. |
| [Get Collaboration Collection](actions/get-collaboration-collection.md) | read | Retrieves collaboration collection from Next Cloud OCS. |
| [Get Collaboration Resource](actions/get-collaboration-resource.md) | read | Retrieves collaboration resource from Next Cloud OCS. |
| [Get Consumer Task](actions/get-consumer-task.md) | read | Retrieves consumer task from Next Cloud OCS. |
| [Get Current Cloud User V2](actions/get-current-cloud-user-v2.md) | read | Retrieves the current cloud user from Next Cloud OCS. |
| [Get Dashboard Layout](actions/get-dashboard-layout.md) | read | Retrieves dashboard layout from Next Cloud OCS. |
| [Get Federation Shared Secret](actions/get-federation-shared-secret.md) | read | Retrieves federation shared secret from Next Cloud OCS. |
| [Get File Reminder](actions/get-file-reminder.md) | read | Retrieves file reminder from Next Cloud OCS. |
| [Get File Template Fields](actions/get-file-template-fields.md) | read | Retrieves file template fields from Next Cloud OCS. |
| [Get Global Workflow](actions/get-global-workflow.md) | read | Retrieves global workflow from Next Cloud OCS. |
| [Get Hovercard](actions/get-hovercard.md) | read | Retrieves hovercard from Next Cloud OCS. |
| [Get Instance Status](actions/get-instance-status.md) | read | Retrieves instance status from Next Cloud OCS. |
| [Get LDAP Config](actions/get-ldap-config.md) | read | Retrieves LDAP config from Next Cloud OCS. |
| [Get Next Provider Task](actions/get-next-provider-task.md) | read | Retrieves next provider task from Next Cloud OCS. |
| [Get Next Provider Task Batch](actions/get-next-provider-task-batch.md) | read | Retrieves next provider task batch from Next Cloud OCS. |
| [Get One Time App Password](actions/get-one-time-app-password.md) | read | Retrieves one time app password from Next Cloud OCS. |
| [Get Profile](actions/get-profile.md) | read | Retrieves profile from Next Cloud OCS. |
| [Get Provider Task File](actions/get-provider-task-file.md) | read | Retrieves provider task file from Next Cloud OCS. |
| [Get Share Token](actions/get-share-token.md) | read | Retrieves share token from Next Cloud OCS. |
| [Get Task Processing Queue Stats](actions/get-task-processing-queue-stats.md) | read | Retrieves task processing queue stats from Next Cloud OCS. |
| [Get Task Processing Task](actions/get-task-processing-task.md) | read | Retrieves task processing task from Next Cloud OCS. |
| [Get Task Processing Task File](actions/get-task-processing-task-file.md) | read | Retrieves task processing task file from Next Cloud OCS. |
| [Get Team Resource](actions/get-team-resource.md) | read | Retrieves team resource from Next Cloud OCS. |
| [Get Templates Path](actions/get-templates-path.md) | create | Retrieves templates path from Next Cloud OCS. |
| [Get Text Processing Task](actions/get-text-processing-task.md) | read | Retrieves text processing task from Next Cloud OCS. |
| [Get Text To Image Result Image](actions/get-text-to-image-result-image.md) | read | Retrieves text to image result image from Next Cloud OCS. |
| [Get Text To Image Task](actions/get-text-to-image-task.md) | read | Retrieves text to image task from Next Cloud OCS. |
| [Get Two Factor State](actions/get-two-factor-state.md) | read | Retrieves two factor state from Next Cloud OCS. |
| [Get Update App Changelog](actions/get-update-app-changelog.md) | read | Retrieves update app changelog from Next Cloud OCS. |
| [Get Update App List](actions/get-update-app-list.md) | read | Retrieves update app list from Next Cloud OCS. |
| [Get User Editable Fields](actions/get-user-editable-fields.md) | read | Retrieves user editable fields from Next Cloud OCS. |
| [Get User Groups Details](actions/get-user-groups-details.md) | read | Retrieves user groups details from Next Cloud OCS. |
| [Get User Subadmins Details](actions/get-user-subadmins-details.md) | read | Retrieves user subadmins details from Next Cloud OCS. |
| [Get User Workflow](actions/get-user-workflow.md) | read | Retrieves user workflow from Next Cloud OCS. |
| [Get Weather Forecast](actions/get-weather-forecast.md) | read | Retrieves weather forecast from Next Cloud OCS. |
| [Get Web Push Vapid Key](actions/get-web-push-vapid-key.md) | read | Retrieves web push vapid key from Next Cloud OCS. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves webhook from Next Cloud OCS. |
| [List App Config Apps](actions/list-app-config-apps.md) | read | Retrieves app config apps from Next Cloud OCS. |
| [List App Config Keys](actions/list-app-config-keys.md) | read | Retrieves app config keys from Next Cloud OCS. |
| [List Cloud Apps V2](actions/list-cloud-apps-v2.md) | read | Retrieves cloud apps from Next Cloud OCS. |
| [List Cloud Groups V2](actions/list-cloud-groups-v2.md) | read | Retrieves cloud groups from Next Cloud OCS. |
| [List Cloud Users V2](actions/list-cloud-users-v2.md) | read | Retrieves cloud users from Next Cloud OCS. |
| [List Consumer Task Types](actions/list-consumer-task-types.md) | read | Retrieves consumer task types from Next Cloud OCS. |
| [List Current User Apps](actions/list-current-user-apps.md) | read | Retrieves the current user apps from Next Cloud OCS. |
| [List Dashboard Statuses](actions/list-dashboard-statuses.md) | read | Retrieves dashboard statuses from Next Cloud OCS. |
| [List Dashboard Widget Items](actions/list-dashboard-widget-items.md) | read | Retrieves dashboard widget items from Next Cloud OCS. |
| [List Dashboard Widget Items V2](actions/list-dashboard-widget-items-v2.md) | read | Retrieves dashboard widget items from Next Cloud OCS. |
| [List Dashboard Widgets](actions/list-dashboard-widgets.md) | read | Retrieves dashboard widgets from Next Cloud OCS. |
| [List Declarative Setting Forms](actions/list-declarative-setting-forms.md) | read | Retrieves declarative setting forms from Next Cloud OCS. |
| [List Deleted Shares](actions/list-deleted-shares.md) | read | Retrieves deleted shares from Next Cloud OCS. |
| [List Direct Editing Templates](actions/list-direct-editing-templates.md) | read | Retrieves direct editing templates from Next Cloud OCS. |
| [List Disabled Users](actions/list-disabled-users.md) | read | Retrieves disabled users from Next Cloud OCS. |
| [List External Mounts](actions/list-external-mounts.md) | read | Retrieves external mounts from Next Cloud OCS. |
| [List File Templates](actions/list-file-templates.md) | read | Retrieves file templates from Next Cloud OCS. |
| [List Folder Tree](actions/list-folder-tree.md) | read | Retrieves folder tree from Next Cloud OCS. |
| [List Global Workflows](actions/list-global-workflows.md) | read | Retrieves global workflows from Next Cloud OCS. |
| [List Group Subadmins](actions/list-group-subadmins.md) | read | Retrieves group subadmins from Next Cloud OCS. |
| [List Group Users](actions/list-group-users.md) | read | Retrieves group users from Next Cloud OCS. |
| [List Group Users Details](actions/list-group-users-details.md) | read | Retrieves group users details from Next Cloud OCS. |
| [List Groups Details](actions/list-groups-details.md) | read | Retrieves groups details from Next Cloud OCS. |
| [List Navigation Apps](actions/list-navigation-apps.md) | read | Retrieves navigation apps from Next Cloud OCS. |
| [List Navigation Settings](actions/list-navigation-settings.md) | read | Retrieves navigation settings from Next Cloud OCS. |
| [List Recent Users](actions/list-recent-users.md) | read | Retrieves the recent users from Next Cloud OCS. |
| [List Reference Providers](actions/list-reference-providers.md) | read | Retrieves reference providers from Next Cloud OCS. |
| [List Search Providers](actions/list-search-providers.md) | read | Retrieves search providers from Next Cloud OCS. |
| [List Sharee Recommendations V2](actions/list-sharee-recommendations-v2.md) | read | Retrieves sharee recommendations from Next Cloud OCS. |
| [List Task Processing Task Types](actions/list-task-processing-task-types.md) | read | Retrieves task processing task types from Next Cloud OCS. |
| [List Task Processing Tasks](actions/list-task-processing-tasks.md) | read | Retrieves task processing tasks from Next Cloud OCS. |
| [List Task Processing Tasks By App](actions/list-task-processing-tasks-by-app.md) | read | Retrieves task processing tasks by app from Next Cloud OCS. |
| [List Team Resources](actions/list-team-resources.md) | read | Retrieves team resources from Next Cloud OCS. |
| [List Text Processing Task Types](actions/list-text-processing-task-types.md) | read | Retrieves text processing task types from Next Cloud OCS. |
| [List Text Processing Tasks By App](actions/list-text-processing-tasks-by-app.md) | read | Retrieves text processing tasks by app from Next Cloud OCS. |
| [List Text To Image Tasks By App](actions/list-text-to-image-tasks-by-app.md) | read | Retrieves text to image tasks by app from Next Cloud OCS. |
| [List Translation Languages](actions/list-translation-languages.md) | read | Retrieves translation languages from Next Cloud OCS. |
| [List Trusted Servers](actions/list-trusted-servers.md) | read | Retrieves trusted servers from Next Cloud OCS. |
| [List Upcoming Calendar Events](actions/list-upcoming-calendar-events.md) | read | Retrieves the upcoming calendar events from Next Cloud OCS. |
| [List User Workflows](actions/list-user-workflows.md) | read | Retrieves user workflows from Next Cloud OCS. |
| [List Users Details](actions/list-users-details.md) | read | Retrieves users details from Next Cloud OCS. |
| [List Weather Favorites](actions/list-weather-favorites.md) | read | Retrieves weather favorites from Next Cloud OCS. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Next Cloud OCS. |
| [Move Cloud Share](actions/move-cloud-share.md) | update | Moves a cloud share in Next Cloud OCS. |
| [Open Local Editor](actions/open-local-editor.md) | create | Opens a local editor in Next Cloud OCS. |
| [Open Local Editor Token](actions/open-local-editor-token.md) | create | Opens a local editor token in Next Cloud OCS. |
| [Register Web Push Device](actions/register-web-push-device.md) | create | Registers a web push device in Next Cloud OCS. |
| [Request Cloud Shared Secret](actions/request-cloud-shared-secret.md) | create | Requests a cloud shared secret from Next Cloud OCS. |
| [Request Federation Shared Secret](actions/request-federation-shared-secret.md) | create | Requests a federation shared secret from Next Cloud OCS. |
| [Request File Ownership Transfer](actions/request-file-ownership-transfer.md) | create | Requests a file ownership transfer from Next Cloud OCS. |
| [Reshare Cloud Share](actions/reshare-cloud-share.md) | update | Reshares a cloud share in Next Cloud OCS. |
| [Resolve Public Reference](actions/resolve-public-reference.md) | read | Resolves a public reference in Next Cloud OCS. |
| [Resolve Public Reference With Post](actions/resolve-public-reference-with-post.md) | create | Resolves a public reference in Next Cloud OCS using POST input. |
| [Resolve Reference](actions/resolve-reference.md) | read | Resolves a reference in Next Cloud OCS. |
| [Resolve Reference With Post](actions/resolve-reference-with-post.md) | create | Resolves a reference in Next Cloud OCS using POST input. |
| [Restore Deleted Share](actions/restore-deleted-share.md) | update | Restores a deleted share in Next Cloud OCS. |
| [Restore User Status Message](actions/restore-user-status-message.md) | delete | Restores a user status message in Next Cloud OCS. |
| [Revoke Cloud Share](actions/revoke-cloud-share.md) | update | Revokes a cloud share in Next Cloud OCS. |
| [Rotate App Password](actions/rotate-app-password.md) | create | Rotates an app password in Next Cloud OCS. |
| [Run LDAP Wizard Action](actions/run-ldap-wizard-action.md) | update | Runs a LDAP wizard action in Next Cloud OCS. |
| [Schedule Consumer Task](actions/schedule-consumer-task.md) | create | Schedules a consumer task in Next Cloud OCS. |
| [Schedule Task Processing Task](actions/schedule-task-processing-task.md) | create | Schedules a task processing task in Next Cloud OCS. |
| [Schedule Text Processing Task](actions/schedule-text-processing-task.md) | create | Schedules a text processing task in Next Cloud OCS. |
| [Schedule Text To Image Task](actions/schedule-text-to-image-task.md) | create | Schedules text to image task in Next Cloud OCS. |
| [Search Collaboration Collections](actions/search-collaboration-collections.md) | read | Finds collaboration collections in Next Cloud OCS. |
| [Search Provider](actions/search-provider.md) | read | Finds provider in Next Cloud OCS. |
| [Search Sharees V2](actions/search-sharees-v2.md) | read | Finds sharees in Next Cloud OCS. |
| [Search Users By Phone](actions/search-users-by-phone.md) | create | Finds users in Next Cloud OCS by phone number. |
| [Send Test Notification To Self](actions/send-test-notification-to-self.md) | create | Sends test notification to self in Next Cloud OCS. |
| [Send User Status Heartbeat](actions/send-user-status-heartbeat.md) | update | Sends a user status heartbeat in Next Cloud OCS. |
| [Set App Config Value](actions/set-app-config-value.md) | update | Sets an app config value in Next Cloud OCS. |
| [Set Cloud Share Permissions](actions/set-cloud-share-permissions.md) | update | Sets cloud share permissions in Next Cloud OCS. |
| [Set Declarative Setting Value](actions/set-declarative-setting-value.md) | update | Sets a declarative setting value in Next Cloud OCS. |
| [Set File Reminder](actions/set-file-reminder.md) | update | Sets a file reminder in Next Cloud OCS. |
| [Set Provider Task Result](actions/set-provider-task-result.md) | update | Sets a provider task result in Next Cloud OCS. |
| [Set Reference Provider](actions/set-reference-provider.md) | update | Sets a reference provider in Next Cloud OCS. |
| [Set Sensitive Declarative Setting Value](actions/set-sensitive-declarative-setting-value.md) | update | Sets a sensitive declarative setting value in Next Cloud OCS. |
| [Test LDAP Config](actions/test-ldap-config.md) | update | Tests a LDAP config in Next Cloud OCS. |
| [Translate Text](actions/translate-text.md) | create | Translates a text in Next Cloud OCS. |
| [Unshare Cloud Share](actions/unshare-cloud-share.md) | update | Unshares a cloud share in Next Cloud OCS. |
| [Update Admin Notification Settings](actions/update-admin-notification-settings.md) | update | Updates an admin notification settings in Next Cloud OCS. |
| [Update Cloud User V2](actions/update-cloud-user-v2.md) | update | Updates a cloud user in Next Cloud OCS. |
| [Update Collaboration Collection](actions/update-collaboration-collection.md) | update | Updates a collaboration collection in Next Cloud OCS. |
| [Update Dashboard Layout](actions/update-dashboard-layout.md) | update | Updates a dashboard layout in Next Cloud OCS. |
| [Update Dashboard Statuses](actions/update-dashboard-statuses.md) | update | Updates dashboard statuses in Next Cloud OCS. |
| [Update Global Workflow](actions/update-global-workflow.md) | update | Updates a global workflow in Next Cloud OCS. |
| [Update Group](actions/update-group.md) | update | Updates a group in Next Cloud OCS. |
| [Update LDAP Config](actions/update-ldap-config.md) | update | Updates a LDAP config in Next Cloud OCS. |
| [Update Notification Settings](actions/update-notification-settings.md) | update | Updates a notification settings in Next Cloud OCS. |
| [Update Profile](actions/update-profile.md) | update | Updates a profile in Next Cloud OCS. |
| [Update Provider Task Progress](actions/update-provider-task-progress.md) | update | Updates a provider task progress in Next Cloud OCS. |
| [Update User Collection](actions/update-user-collection.md) | update | Updates a user collection in Next Cloud OCS. |
| [Update User Workflow](actions/update-user-workflow.md) | update | Updates a user workflow in Next Cloud OCS. |
| [Update Weather Favorites](actions/update-weather-favorites.md) | update | Updates weather favorites in Next Cloud OCS. |
| [Update Weather Location](actions/update-weather-location.md) | update | Updates a weather location in Next Cloud OCS. |
| [Update Weather Mode](actions/update-weather-mode.md) | update | Updates a weather mode in Next Cloud OCS. |
| [Update Weather Personal Data Use](actions/update-weather-personal-data-use.md) | update | Updates a weather personal data use in Next Cloud OCS. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in Next Cloud OCS. |
| [Upload Provider Task File](actions/upload-provider-task-file.md) | create | Uploads a provider task file to Next Cloud OCS. |
| [Wipe User Devices](actions/wipe-user-devices.md) | update | Wipes user devices in Next Cloud OCS. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Next Cloud OCS. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Next Cloud OCS. |
| [Disable User](actions/disable-user.md) | update | Disables a user in Next Cloud OCS. |
| [Enable User](actions/enable-user.md) | update | Enables a user in Next Cloud OCS. |
| [List Users](actions/list-users.md) | read | Retrieves users from Next Cloud OCS. |
| [Resend User Welcome Email](actions/resend-user-welcome-email.md) | create | Resends a user welcome email in Next Cloud OCS. |
| [Update User Field](actions/update-user-field.md) | update | Updates a user field in Next Cloud OCS. |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Group](actions/add-user-to-group.md) | create | Adds a user to a group in Next Cloud OCS. |
| [Get User Groups](actions/get-user-groups.md) | read | Retrieves user groups from Next Cloud OCS. |
| [Remove User From Group](actions/remove-user-from-group.md) | delete | Removes a user from a group in Next Cloud OCS. |

### User Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Metadata](actions/get-user-metadata.md) | read | Retrieves user metadata from Next Cloud OCS. |

### User Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Preference](actions/delete-user-preference.md) | delete | Deletes a user preference from Next Cloud OCS. |
| [Set User Preference](actions/set-user-preference.md) | update | Sets a user preference in Next Cloud OCS. |

### User Preferences

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Preferences](actions/delete-user-preferences.md) | delete | Deletes user preferences from Next Cloud OCS. |
| [Set User Preferences](actions/set-user-preferences.md) | update | Sets user preferences in Next Cloud OCS. |

### User Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Backup User Status](actions/get-backup-user-status.md) | read | Retrieves backup user status from Next Cloud OCS. |
| [Get Own Status](actions/get-own-status.md) | read | Retrieves your status from Next Cloud OCS. |
| [Get User Status](actions/get-user-status.md) | read | Retrieves user status from Next Cloud OCS. |
| [List User Statuses](actions/list-user-statuses.md) | read | Retrieves user statuses from Next Cloud OCS. |
| [Set Own Status](actions/set-own-status.md) | update | Sets your status in Next Cloud OCS. |
| [Set Predefined Status Message](actions/set-predefined-status-message.md) | update | Sets a predefined status message in Next Cloud OCS. |

### Weather Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Weather Location](actions/get-weather-location.md) | read | Retrieves weather location from Next Cloud OCS. |

