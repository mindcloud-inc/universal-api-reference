# <img src="https://images.mindcloud.co/apps/icons/beamer_1773678914443.png" alt="Beamer logo" width="28" height="28"> Beamer: Universal API

Manage product announcements, posts, unread counts, and NPS checks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/beamer/latest
- **Category:** Support / Customer Success
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getbeamer.com/
- **Vendor API docs:** https://help.userflow.com/beamer/docs/beamer-api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Count Post Comments](actions/count-post-comments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beamer/actions/count-post-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postId": 1
  }
}'
```

## Actions (18)

### Announcement

| Action | Operation | Description |
| --- | --- | --- |
| [Count Posts](actions/count-posts.md) | read | Retrieves a post count from Beamer. |
| [Create Post](actions/create-post.md) | create | Creates a new post in Beamer. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from Beamer. |
| [Get Post By ID](actions/get-post-by-id.md) | read | Retrieves a post from Beamer by ID. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Beamer. |
| [List Unread Posts](actions/list-unread-posts.md) | read | Retrieves unread posts from Beamer. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in Beamer. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post Comment](actions/create-post-comment.md) | create | Creates a new post comment in Beamer. |
| [List Post Comments](actions/list-post-comments.md) | read | Retrieves comments for a post from Beamer. |

### Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed URL](actions/get-feed-url.md) | read | Retrieves the Beamer feed URL for a user. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post Reaction](actions/create-post-reaction.md) | read | Creates a post reaction in Beamer. |
| [Delete Post Reaction](actions/delete-post-reaction.md) | delete | Deletes a post reaction from Beamer. |
| [Ping API](actions/ping-api.md) | create | Pings the Beamer API to verify connectivity. |

### Post Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Count Post Comments](actions/count-post-comments.md) | read | Retrieves a post comment count from Beamer. |

### Post Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [Count Post Reactions](actions/count-post-reactions.md) | read | Retrieves a post reaction count from Beamer. |
| [Get Post Reaction By ID](actions/get-post-reaction-by-id.md) | read | Retrieves a post reaction from Beamer. |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Reactions](actions/list-post-reactions.md) | read | Retrieves reactions for a post from Beamer. |

### Unread Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Unread Count](actions/get-unread-count.md) | read | Retrieves the unread post count from Beamer. |

