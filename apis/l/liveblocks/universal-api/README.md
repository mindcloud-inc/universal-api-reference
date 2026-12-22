# <img src="https://images.mindcloud.co/apps/icons/liveblocks-icon_1775759287783.png" alt="Liveblocks logo" width="28" height="28"> Liveblocks: Universal API

Liveblocks REST API for rooms, comments, notifications, groups, users, and related collaboration resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/liveblocks/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 57
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://liveblocks.io
- **Vendor API docs:** https://liveblocks.io/docs/api-reference/rest-api-endpoints

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Rooms](actions/get-rooms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/liveblocks/actions/get-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (57)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | create | Creates an access token in Liveblocks. |
| [Get ID Token](actions/get-id-token.md) | create | Creates an ID token in Liveblocks. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment](actions/get-attachment.md) | read | Retrieves an attachment from Liveblocks. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Comment Reaction](actions/add-comment-reaction.md) | create | Creates a comment reaction in Liveblocks. |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Liveblocks. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes an existing comment from Liveblocks. |
| [Edit Comment](actions/edit-comment.md) | update | Updates an existing comment in Liveblocks. |
| [Edit Comment Metadata](actions/edit-comment-metadata.md) | update | Updates comment metadata in Liveblocks. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Liveblocks. |
| [Remove Comment Reaction](actions/remove-comment-reaction.md) | delete | Deletes a comment reaction from Liveblocks. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Notification Settings](actions/delete-notification-settings.md) | delete | Deletes notification settings from Liveblocks. |
| [Delete Room Subscription Settings](actions/delete-room-subscription-settings.md) | delete | Deletes room subscription settings from Liveblocks. |
| [Get Notification Settings](actions/get-notification-settings.md) | read | Retrieves notification settings from Liveblocks. |
| [Get Room Subscription Settings](actions/get-room-subscription-settings.md) | read | Retrieves room subscription settings from Liveblocks. |
| [Get Thread Subscriptions](actions/get-thread-subscriptions.md) | read | Retrieves thread subscriptions from Liveblocks. |
| [Get User Room Subscription Settings](actions/get-user-room-subscription-settings.md) | read | Retrieves user room subscription settings from Liveblocks. |
| [Subscribe To Thread](actions/subscribe-to-thread.md) | update | Updates a Liveblocks thread subscription by subscribing a user. |
| [Unsubscribe From Thread](actions/unsubscribe-from-thread.md) | update | Updates a Liveblocks thread subscription by unsubscribing a user. |
| [Update Notification Settings](actions/update-notification-settings.md) | update | Updates notification settings in Liveblocks. |
| [Update Room Subscription Settings](actions/update-room-subscription-settings.md) | update | Updates room subscription settings in Liveblocks. |

### Threads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Thread](actions/create-thread.md) | create | Creates a new thread in Liveblocks. |
| [Delete Thread](actions/delete-thread.md) | delete | Deletes an existing thread from Liveblocks. |
| [Edit Thread Metadata](actions/edit-thread-metadata.md) | update | Updates thread metadata in Liveblocks. |
| [Get Room Threads](actions/get-room-threads.md) | read | Retrieves threads from a Liveblocks room. |
| [Get Thread](actions/get-thread.md) | read | Retrieves a thread from Liveblocks. |
| [Mark Thread As Resolved](actions/mark-thread-as-resolved.md) | update | Marks a thread as resolved in Liveblocks. |
| [Mark Thread As Unresolved](actions/mark-thread-as-unresolved.md) | update | Marks a thread as unresolved in Liveblocks. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Members](actions/add-group-members.md) | update | Updates a Liveblocks group by adding members. |
| [Apply JSON Patch To Storage](actions/apply-json-patch-to-storage.md) | update | Updates Liveblocks storage with a JSON patch. |
| [Broadcast Event To Room](actions/broadcast-event-to-room.md) | create | Broadcasts an event to a Liveblocks room. |
| [Create Group](actions/create-group.md) | create | Creates a new group in Liveblocks. |
| [Create Room](actions/create-room.md) | create | Creates a new room in Liveblocks. |
| [Delete All Inbox Notifications](actions/delete-all-inbox-notifications.md) | delete | Deletes all inbox notifications from Liveblocks. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Liveblocks. |
| [Delete Inbox Notification](actions/delete-inbox-notification.md) | delete | Deletes an inbox notification from Liveblocks. |
| [Delete Room](actions/delete-room.md) | delete | Deletes an existing room from Liveblocks. |
| [Delete Storage Document](actions/delete-storage-document.md) | delete | Deletes a storage document from Liveblocks. |
| [Get All Inbox Notifications](actions/get-all-inbox-notifications.md) | read | Retrieves all inbox notifications from Liveblocks. |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Liveblocks. |
| [Get Groups](actions/get-groups.md) | read | Retrieves groups from Liveblocks. |
| [Get Inbox Notification](actions/get-inbox-notification.md) | read | Retrieves an inbox notification from Liveblocks. |
| [Get Room](actions/get-room.md) | read | Retrieves a room from Liveblocks. |
| [Get Rooms](actions/get-rooms.md) | read | Retrieves rooms from Liveblocks. |
| [Get Storage Document](actions/get-storage-document.md) | read | Retrieves a storage document from Liveblocks. |
| [Get Thread Inbox Notifications](actions/get-thread-inbox-notifications.md) | read | Retrieves thread inbox notifications from Liveblocks. |
| [Get User Groups](actions/get-user-groups.md) | read | Retrieves groups for a user in Liveblocks. |
| [Initialize Storage Document](actions/initialize-storage-document.md) | create | Creates a storage document in Liveblocks. |
| [Mark Inbox Notification As Read](actions/mark-inbox-notification-as-read.md) | update | Marks an inbox notification as read in Liveblocks. |
| [Prewarm Room](actions/prewarm-room.md) | read | Prewarms a room in Liveblocks. |
| [Remove Group Members](actions/remove-group-members.md) | update | Updates a Liveblocks group by removing members. |
| [Trigger Inbox Notification](actions/trigger-inbox-notification.md) | create | Creates an inbox notification in Liveblocks. |
| [Update Room](actions/update-room.md) | update | Updates an existing room in Liveblocks. |
| [Update Room ID](actions/update-room-id.md) | update | Updates a room ID in Liveblocks. |
| [Update Room Organization ID](actions/update-room-organization-id.md) | update | Updates a room organization ID in Liveblocks. |
| [Upsert Room](actions/upsert-room.md) | update | Updates a room in Liveblocks, or creates it if missing. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Active Users](actions/get-active-users.md) | read | Retrieves active users from a Liveblocks room. |
| [Set Ephemeral Presence](actions/set-ephemeral-presence.md) | update | Updates ephemeral presence in a Liveblocks room. |

