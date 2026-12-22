# <img src="https://images.mindcloud.co/apps/icons/productlift-icon_1776693849919.png" alt="ProductLift logo" width="28" height="28"> ProductLift: Universal API

ProductLift is a customer feedback, roadmap, changelog, and product vision platform for collecting ideas, managing posts and comments, organizing categories, tabs, sections, statuses, groups, tags, users, and moderation workflows through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/productLift/latest
- **Category:** Support / Customer Success
- **Actions:** 75
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.productlift.dev
- **Vendor API docs:** https://developer.productlift.dev/api/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Portal](actions/get-portal.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productLift/actions/get-portal/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (75)

### Anonymous Vote

| Action | Operation | Description |
| --- | --- | --- |
| [Revoke Anonymous Vote](actions/revoke-anonymous-vote.md) | delete |  |
| [Vote Anonymously](actions/vote-anonymously.md) | create |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create |  |
| [Delete Category](actions/delete-category.md) | delete |  |
| [List Categories](actions/list-categories.md) | read |  |
| [Update Category](actions/update-category.md) | update |  |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [Delete Comment](actions/delete-comment.md) | delete |  |
| [List Comments](actions/list-comments.md) | read |  |
| [Update Comment](actions/update-comment.md) | update |  |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Create Feedback](actions/create-feedback.md) | create |  |
| [Delete Feedback](actions/delete-feedback.md) | delete |  |
| [List Feedback](actions/list-feedback.md) | read |  |
| [Update Feedback](actions/update-feedback.md) | update |  |

### Feedback Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Feedback](actions/summarize-feedback.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Group](actions/create-group.md) | create |  |
| [Delete Group](actions/delete-group.md) | delete |  |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Update Group](actions/update-group.md) | update |  |

### Group Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Group](actions/add-user-to-group.md) | create |  |
| [Remove User From Group](actions/remove-user-from-group.md) | delete |  |

### Group User

| Action | Operation | Description |
| --- | --- | --- |
| [List Group Users](actions/list-group-users.md) | read |  |

### Moderation Item

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Moderation Item](actions/approve-moderation-item.md) | update |  |
| [List Pending Moderation Items](actions/list-pending-moderation-items.md) | read |  |
| [List Rejected Moderation Items](actions/list-rejected-moderation-items.md) | read |  |
| [Reject Moderation Item](actions/reject-moderation-item.md) | update |  |

### Plan Type

| Action | Operation | Description |
| --- | --- | --- |
| [List User Plan Types](actions/list-user-plan-types.md) | read |  |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portal](actions/get-portal.md) | read |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Adjust Post Text](actions/adjust-post-text.md) | update |  |
| [Create Post](actions/create-post.md) | create |  |
| [Delete Post](actions/delete-post.md) | delete |  |
| [Get Post](actions/get-post.md) | read |  |
| [Improve Post Writing](actions/improve-post-writing.md) | update |  |
| [List Posts](actions/list-posts.md) | read |  |
| [List Posts For Tab](actions/list-posts-for-tab.md) | read |  |
| [Search Duplicate Posts](actions/search-duplicate-posts.md) | read |  |
| [Search Posts Within Tab](actions/search-posts-within-tab.md) | read |  |
| [Toggle Post Publish](actions/toggle-post-publish.md) | update |  |
| [Update Post](actions/update-post.md) | update |  |

### Product Vision

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Product Vision](actions/create-or-update-product-vision.md) | update |  |
| [Delete Product Vision](actions/delete-product-vision.md) | delete |  |
| [Generate Product Vision](actions/generate-product-vision.md) | create |  |
| [Get Product Vision](actions/get-product-vision.md) | read |  |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Create Section](actions/create-section.md) | create |  |
| [Delete Section](actions/delete-section.md) | delete |  |
| [List Child Sections](actions/list-child-sections.md) | read |  |
| [List Root Sections](actions/list-root-sections.md) | read |  |
| [Update Section](actions/update-section.md) | update |  |

### Segment Metadata Key

| Action | Operation | Description |
| --- | --- | --- |
| [List User Segment Metadata Keys](actions/list-user-segment-metadata-keys.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Create Status](actions/create-status.md) | create |  |
| [Delete Status](actions/delete-status.md) | delete |  |
| [List Statuses](actions/list-statuses.md) | read |  |
| [Update Status](actions/update-status.md) | update |  |

### Tab

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tab](actions/get-tab.md) | read |  |
| [List Tabs](actions/list-tabs.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [List Tags](actions/list-tags.md) | read |  |
| [Update Tag](actions/update-tag.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Block Users](actions/bulk-block-users.md) | update |  |
| [Bulk Delete Users](actions/bulk-delete-users.md) | delete |  |
| [Bulk Unblock Users](actions/bulk-unblock-users.md) | update |  |
| [Create User](actions/create-user.md) | create |  |
| [Delete User](actions/delete-user.md) | delete |  |
| [Find User By Email](actions/find-user-by-email.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |
| [Update User](actions/update-user.md) | update |  |

### User Group Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List User Group Filters](actions/list-user-group-filters.md) | read |  |

### Vote

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Votes](actions/list-post-votes.md) | read |  |
| [Revoke User Vote](actions/revoke-user-vote.md) | delete |  |
| [Vote With User](actions/vote-with-user.md) | create |  |

### Widget

| Action | Operation | Description |
| --- | --- | --- |
| [Get Widget](actions/get-widget.md) | read |  |
| [List Widgets](actions/list-widgets.md) | read |  |

