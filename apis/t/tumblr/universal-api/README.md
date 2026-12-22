# <img src="https://images.mindcloud.co/apps/icons/tumblr_1772824096009.png" alt="Tumblr logo" width="28" height="28"> Tumblr: Universal API

Create posts, follow blogs, and manage blog engagement

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tumblr/latest
- **Category:** Marketing / Social Media
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tumblr.com
- **Vendor API docs:** https://www.tumblr.com/docs/en/api/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check If Blog Is Followed By Another Blog](actions/check-if-blog-is-followed-by-another-blog.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tumblr/actions/check-if-blog-is-followed-by-another-blog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blogIdentifier": "string",
    "query": "string"
  }
}'
```

## Actions (30)

### Blog

| Action | Operation | Description |
| --- | --- | --- |
| [Check If Blog Is Followed By Another Blog](actions/check-if-blog-is-followed-by-another-blog.md) | read | Checks whether a Tumblr blog is followed by another blog. |
| [Follow Blog](actions/follow-blog.md) | create | Follows a Tumblr blog from the user account. |
| [Get Blog Avatar](actions/get-blog-avatar.md) | read | Retrieves a Tumblr blog avatar by size. |
| [Get Blog Info](actions/get-blog-info.md) | read | Retrieves information for a Tumblr blog. |
| [List Blog Blocks](actions/list-blog-blocks.md) | read | Retrieves blocked blogs for a Tumblr blog. |
| [List Blog Following](actions/list-blog-following.md) | read | Retrieves blogs followed by a Tumblr blog. |
| [List User Following](actions/list-user-following.md) | read | Retrieves blogs followed by the Tumblr user. |
| [Unfollow Blog](actions/unfollow-blog.md) | delete | Unfollows a Tumblr blog from the user account. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Post Notes](actions/get-post-notes.md) | read | Retrieves notes for a Tumblr post. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Blog Notifications](actions/list-blog-notifications.md) | read | Retrieves activity notifications for a Tumblr blog. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post (NPF)](actions/create-post-npf.md) | create | Creates a new Tumblr post using NPF. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from Tumblr. |
| [Get Post (NPF)](actions/get-post-npf.md) | read | Retrieves a Tumblr post using NPF. |
| [Get Published Blog Posts](actions/get-published-blog-posts.md) | read | Retrieves published posts from a Tumblr blog. |
| [Get User Dashboard](actions/get-user-dashboard.md) | read | Retrieves the authenticated user's Tumblr dashboard. |
| [Like Post](actions/like-post.md) | create | Likes a Tumblr post from the user account. |
| [List Blog Likes](actions/list-blog-likes.md) | read | Retrieves liked posts from a Tumblr blog. |
| [List Draft Posts](actions/list-draft-posts.md) | read | Retrieves draft posts from a Tumblr blog. |
| [List Queued Posts](actions/list-queued-posts.md) | read | Retrieves queued posts from a Tumblr blog. |
| [List Submission Posts](actions/list-submission-posts.md) | read | Retrieves submission posts from a Tumblr blog. |
| [List Tagged Posts](actions/list-tagged-posts.md) | read | Retrieves Tumblr posts with a specific tag. |
| [List User Likes](actions/list-user-likes.md) | read | Retrieves posts liked by the Tumblr user. |
| [Reblog Post (NPF)](actions/reblog-post-npf.md) | create | Reblogs a Tumblr post using NPF. |
| [Unlike Post](actions/unlike-post.md) | delete | Removes a like from a Tumblr post. |
| [Update Post (NPF)](actions/update-post-npf.md) | update | Updates an existing Tumblr post using NPF. |

### Post Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Reorder Queued Posts](actions/reorder-queued-posts.md) | update | Reorders queued posts in a Tumblr blog. |
| [Shuffle Queued Posts](actions/shuffle-queued-posts.md) | update | Shuffles queued posts in a Tumblr blog. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read | Retrieves account information for the Tumblr user. |
| [Get User Limits](actions/get-user-limits.md) | read | Retrieves Tumblr posting limits for the user. |
| [List Blog Followers](actions/list-blog-followers.md) | read | Retrieves followers of a Tumblr blog. |

