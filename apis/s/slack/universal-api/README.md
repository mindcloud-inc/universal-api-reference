# <img src="https://images.mindcloud.co/apps/icons/image-2824-vectorized_1777321878663.png" alt="Slack logo" width="28" height="28"> Slack: Universal API

Chat in channels, share knowledge, automate workflows, and join huddles.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/slack/latest
- **Category:** Communication / Team Messaging
- **Actions:** 43
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://slack.com/
- **Vendor API docs:** https://docs.slack.dev/reference/methods/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slack/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (43)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Slack. |
| [Get Channel Information](actions/get-channel-information.md) | read | Retrieves conversation details from a Slack workspace. |
| [Join Channel](actions/join-channel.md) | update | Joins an existing conversation in Slack. |
| [Leave Channel](actions/leave-channel.md) | delete | Leaves an existing conversation in Slack. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from a Slack workspace. |
| [Set Channel Topic](actions/set-channel-topic.md) | update | Updates a conversation topic in Slack. |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Open Conversation](actions/open-conversation.md) | create | Opens or resumes a direct conversation in Slack. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Complete File Upload](actions/complete-file-upload.md) | create |  |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing file from Slack. |
| [Get File Information](actions/get-file-information.md) | read | Retrieves file details from a Slack workspace. |
| [Get File Upload URL](actions/get-file-upload-url.md) | create |  |
| [List Files](actions/list-files.md) | read | Retrieves files from a Slack workspace. |
| [Upload File Bytes](actions/upload-file-bytes.md) | create |  |

### List Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create List Item](actions/create-list-item.md) | create |  |
| [Delete List Item](actions/delete-list-item.md) | delete |  |
| [Delete List Items](actions/delete-list-items.md) | delete |  |
| [Get List Item](actions/get-list-item.md) | read |  |
| [List Items](actions/list-items.md) | read |  |
| [Update List Item Cells](actions/update-list-item-cells.md) | update |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create |  |
| [Update List](actions/update-list.md) | update |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Message](actions/delete-message.md) | delete | Deletes an existing message from Slack. |
| [List Channel Messages](actions/list-channel-messages.md) | read | Retrieves channel messages and events from Slack. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Scheduled Message](actions/delete-scheduled-message.md) | delete | Deletes a scheduled message from Slack. |
| [List Message Replies](actions/list-message-replies.md) | read | Retrieves replies from a Slack conversation thread. |
| [List Scheduled Messages](actions/list-scheduled-messages.md) | read | Retrieves scheduled messages from a Slack workspace. |
| [Schedule Message](actions/schedule-message.md) | create | Creates a scheduled message in Slack. |
| [Send Channel Message](actions/send-channel-message.md) | create | Creates a new message in a Slack channel. |
| [Send Channel Message with Blocks](actions/send-channel-message-with-blocks.md) | create |  |
| [Send User Message](actions/send-user-message.md) | create | Creates a new direct message in Slack. |
| [Update Message](actions/update-message.md) | update | Updates an existing message in Slack. |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Add Reaction](actions/add-reaction.md) | create | Adds a reaction to an item in Slack. |
| [List Message Reactions](actions/list-message-reactions.md) | read | Retrieves reactions for an item in Slack. |
| [List User Reactions](actions/list-user-reactions.md) | read | Retrieves reactions made by a Slack user. |
| [Remove Reaction](actions/remove-reaction.md) | delete | Removes a reaction from an item in Slack. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Set Presence](actions/set-status.md) | update | Updates the current user's Slack presence. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Invite User to Channel](actions/invite-user-to-channel.md) | create | Invites users to a Slack channel. |
| [Search Channels and Users](actions/search-channels-and-users.md) | read | Finds Slack channels and users by search query. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read | Retrieves user details from a Slack workspace. |
| [Kick User From Channel](actions/kick-user-from-channel.md) | delete | Removes a user from a Slack conversation. |
| [List Channel Members](actions/list-channel-members.md) | read | Retrieves conversation members from a Slack workspace. |
| [List Users](actions/list-users.md) | read | Retrieves users from a Slack workspace. |
| [Search User By Email](actions/search-user-by-email.md) | read | Finds a Slack user by email address. |

