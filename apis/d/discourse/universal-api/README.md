# <img src="https://images.mindcloud.co/apps/icons/unnamed-3_1774033976220.png" alt="Discourse logo" width="28" height="28"> Discourse: Universal API

Manage communities, topics, posts, and users in Discourse forums.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/discourse/latest
- **Category:** Marketing / Social Media
- **Actions:** 78
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.discourse.org
- **Vendor API docs:** https://docs.discourse.org/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Latest Topics](actions/list-latest-topics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/list-latest-topics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (78)

### Backup

| Action | Operation | Description |
| --- | --- | --- |
| [Create Backup](actions/create-backup.md) | create | Creates a new backup in Discourse. |
| [Send Download Backup Email](actions/send-download-backup-email.md) | update | Sends a Discourse backup download email. |

### Badge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Badge](actions/create-badge.md) | create | Creates a new badge in Discourse. |
| [Delete Badge](actions/delete-badge.md) | delete | Deletes an existing badge from Discourse. |
| [List User Badges](actions/list-user-badges.md) | read | Retrieves badges for a Discourse user. |
| [Update Badge](actions/update-badge.md) | update | Updates an existing badge in Discourse. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Discourse. |
| [Get Category](actions/get-category.md) | read | Retrieves a forum category from Discourse. |
| [List Categories](actions/list-categories.md) | read | Retrieves forum categories from Discourse. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in Discourse. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Add Group Members](actions/add-group-members.md) | update | Adds members to a Discourse group. |
| [Create Group](actions/create-group.md) | create | Creates a new group in Discourse. |
| [Delete Group](actions/delete-group.md) | delete | Deletes an existing group from Discourse. |
| [Get Group](actions/get-group.md) | read | Retrieves a specific group from Discourse. |
| [Get Group By Id](actions/get-group-by-id.md) | read | Retrieves a Discourse group by ID. |
| [List Groups](actions/list-groups.md) | read | Retrieves user groups from Discourse. |
| [Remove Group Members](actions/remove-group-members.md) | update | Removes members from a Discourse group. |
| [Update Group](actions/update-group.md) | update | Updates an existing group in Discourse. |

### Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invite](actions/create-invite.md) | create | Creates a new invite in Discourse. |
| [Create Multiple Invites](actions/create-multiple-invites.md) | create | Creates multiple user invites in Discourse. |
| [Invite Group To Topic](actions/invite-group-to-topic.md) | create | Invites a group to a Discourse topic. |
| [Invite To Topic](actions/invite-to-topic.md) | create | Invites a user to a Discourse topic. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notifications](actions/get-notifications.md) | read | Retrieves notifications for the current Discourse user. |
| [Mark Notifications As Read](actions/mark-notifications-as-read.md) | update | Marks current Discourse notifications as read. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from Discourse. |
| [Get Post](actions/get-post.md) | read | Retrieves a single post from Discourse. |
| [Get Topic Posts](actions/get-topic-posts.md) | read | Retrieves selected posts from a Discourse topic. |
| [Like Post](actions/like-post.md) | update | Adds a like to a Discourse post. |
| [List Post Replies](actions/list-post-replies.md) | read | Retrieves replies to a Discourse post. |
| [List Posts](actions/list-posts.md) | read | Retrieves latest posts across Discourse topics. |
| [Lock Post](actions/lock-post.md) | update | Locks a Discourse post from being edited. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in Discourse. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds Discourse content by search term. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Basic Info](actions/get-site-basic-info.md) | read | Retrieves basic site information from Discourse. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a specific tag from Discourse. |
| [List Tags](actions/list-tags.md) | read | Retrieves forum tags from Discourse. |

### Tag Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag Group](actions/create-tag-group.md) | create | Creates a new tag group in Discourse. |
| [Update Tag Group](actions/update-tag-group.md) | update | Updates an existing tag group in Discourse. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Bookmark Topic](actions/bookmark-topic.md) | update | Adds a bookmark to a Discourse topic. |
| [Create Topic](actions/create-topic.md) | create | Creates a new topic in Discourse. |
| [Delete Topic](actions/delete-topic.md) | delete | Deletes an existing topic from Discourse. |
| [Get Topic](actions/get-topic.md) | read | Retrieves a single topic from Discourse. |
| [Get Topic By External ID](actions/get-topic-by-external-id.md) | read | Retrieves a Discourse topic by external ID. |
| [List Category Topics](actions/list-category-topics.md) | read | Retrieves topics from a Discourse category. |
| [List Latest Topics](actions/list-latest-topics.md) | read | Retrieves the latest topics from Discourse. |
| [List Top Topics](actions/list-top-topics.md) | read | Retrieves top Discourse topics for a selected period. |
| [Set Topic Notification Level](actions/set-topic-notification-level.md) | update | Updates a topic's notification level in Discourse. |
| [Update Topic](actions/update-topic.md) | update | Updates an existing topic in Discourse. |
| [Update Topic Status](actions/update-topic-status.md) | update | Updates a topic's status in Discourse. |
| [Update Topic Timestamp](actions/update-topic-timestamp.md) | update | Updates the timestamp of a Discourse topic. |

### Topic Timer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Topic Timer](actions/create-topic-timer.md) | create | Creates a topic timer in Discourse. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Abort Multipart Upload](actions/abort-multipart-upload.md) | delete | Aborts a multipart upload in Discourse. |
| [Batch Presign Multipart Parts](actions/batch-presign-multipart-parts.md) | create | Generates presigned URLs for multipart upload parts in Discourse. |
| [Complete External Upload](actions/complete-external-upload.md) | create | Completes an external upload in Discourse. |
| [Complete Multipart Upload](actions/complete-multipart-upload.md) | create | Completes a multipart upload in Discourse. |
| [Create Multipart Upload](actions/create-multipart-upload.md) | create | Creates a multipart upload in Discourse. |
| [Create Upload](actions/create-upload.md) | create | Creates a new upload in Discourse. |
| [Generate Presigned Put](actions/generate-presigned-put.md) | create | Generates a presigned upload URL in Discourse. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Activate User](actions/activate-user.md) | update | Activates an existing user in Discourse. |
| [Anonymize User](actions/anonymize-user.md) | update | Anonymizes an existing user in Discourse. |
| [Change Password](actions/change-password.md) | update | Changes the password for a Discourse user. |
| [Create User](actions/create-user.md) | create | Creates a new user in Discourse. |
| [Deactivate User](actions/deactivate-user.md) | update | Deactivates an existing user in Discourse. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Discourse. |
| [Get User](actions/get-user.md) | read | Retrieves a Discourse user by username. |
| [Get User Emails](actions/get-user-emails.md) | read | Retrieves a Discourse user's email addresses. |
| [List Group Members](actions/list-group-members.md) | read | Retrieves members of a Discourse group. |
| [List Public Users](actions/list-public-users.md) | read | Retrieves public forum users from Discourse. |
| [List User Actions](actions/list-user-actions.md) | read | Retrieves recent user actions from Discourse. |
| [Log Out User](actions/log-out-user.md) | update | Logs an existing Discourse user out. |
| [Refresh Gravatar](actions/refresh-gravatar.md) | update | Refreshes the Gravatar for a Discourse user. |
| [Send Password Reset Email](actions/send-password-reset-email.md) | create | Sends a Discourse password reset email. |
| [Silence User](actions/silence-user.md) | update | Silences an existing user in Discourse. |
| [Suspend User](actions/suspend-user.md) | update | Suspends an existing user in Discourse. |
| [Update Avatar](actions/update-avatar.md) | update | Updates the avatar for a Discourse user. |
| [Update Email](actions/update-email.md) | update | Updates a Discourse user's email address. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Discourse. |
| [Update Username](actions/update-username.md) | update | Updates the username for a Discourse user. |

