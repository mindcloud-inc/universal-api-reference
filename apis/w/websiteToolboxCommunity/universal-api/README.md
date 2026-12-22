# <img src="https://images.mindcloud.co/apps/icons/website-toolbox-community-icon_1775660563987.png" alt="Website Toolbox Community logo" width="28" height="28"> Website Toolbox Community: Universal API

Website Toolbox Community wraps the Website Toolbox REST API for managing community categories, moderators, conversations, messages, posts, topics, user groups, users, and related forum resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/websiteToolboxCommunity/latest
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.websitetoolbox.com
- **Vendor API docs:** https://www.websitetoolbox.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Categories](actions/list-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/websiteToolboxCommunity/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (35)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create |  |
| [Delete Category](actions/delete-category.md) | delete |  |
| [Get Category](actions/get-category.md) | read |  |
| [List Categories](actions/list-categories.md) | read |  |
| [Update Category](actions/update-category.md) | update |  |

### Category Permission

| Action | Operation | Description |
| --- | --- | --- |
| [List Category Permissions](actions/list-category-permissions.md) | read |  |
| [Update Category Permission](actions/update-category-permission.md) | update |  |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create |  |
| [Delete Conversation](actions/delete-conversation.md) | delete |  |
| [Get Conversation](actions/get-conversation.md) | read |  |
| [List Conversations](actions/list-conversations.md) | read |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create |  |
| [Get Message](actions/get-message.md) | read |  |
| [List Messages](actions/list-messages.md) | read |  |

### Moderator

| Action | Operation | Description |
| --- | --- | --- |
| [Create Moderator](actions/create-moderator.md) | create |  |
| [Delete Moderator](actions/delete-moderator.md) | delete |  |
| [Get Moderator](actions/get-moderator.md) | read |  |
| [List Moderators](actions/list-moderators.md) | read |  |
| [Update Moderator](actions/update-moderator.md) | update |  |

### Page View

| Action | Operation | Description |
| --- | --- | --- |
| [List Page Views](actions/list-page-views.md) | read |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create |  |
| [Delete Post](actions/delete-post.md) | delete |  |
| [Get Post](actions/get-post.md) | read |  |
| [List Posts](actions/list-posts.md) | read |  |
| [Update Post](actions/update-post.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [Create Topic](actions/create-topic.md) | create |  |
| [Delete Topic](actions/delete-topic.md) | delete |  |
| [Get Topic](actions/get-topic.md) | read |  |
| [List Topics](actions/list-topics.md) | read |  |
| [Update Topic](actions/update-topic.md) | update |  |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Group](actions/create-user-group.md) | create |  |
| [Get User Group](actions/get-user-group.md) | read |  |
| [List User Groups](actions/list-user-groups.md) | read |  |
| [Update User Group](actions/update-user-group.md) | update |  |

