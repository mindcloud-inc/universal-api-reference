# <img src="https://images.mindcloud.co/apps/icons/canny_1773694782306.png" alt="Canny logo" width="28" height="28"> Canny: Universal API

Manage feedback boards, posts, comments, votes, and users

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/canny/latest
- **Category:** Support / Customer Success
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://canny.io
- **Vendor API docs:** https://developers.canny.io/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Boards](actions/list-boards.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canny/actions/list-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [List Boards](actions/list-boards.md) | read | Retrieves all available boards from Canny. |
| [Retrieve Board](actions/retrieve-board.md) | read | Retrieves a single board from Canny. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Canny. |
| [List Categories](actions/list-categories.md) | read | Retrieves all available categories from Canny. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Canny. |
| [List Comments](actions/list-comments.md) | read | Retrieves all available comments from Canny. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves all available companies from Canny. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Canny. |

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entry](actions/create-entry.md) | create | Creates a new entry in Canny. |
| [List Entries](actions/list-entries.md) | read | Retrieves all available entries from Canny. |

### Idea

| Action | Operation | Description |
| --- | --- | --- |
| [List Ideas](actions/list-ideas.md) | read | Retrieves all available ideas from Canny. |
| [Merge Idea](actions/merge-idea.md) | update | Merges an idea into another idea in Canny. |
| [Retrieve Idea](actions/retrieve-idea.md) | read | Retrieves a single idea from Canny. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Change Post Category](actions/change-post-category.md) | update | Updates a post category in Canny. |
| [Change Post Status](actions/change-post-status.md) | update | Updates a post status in Canny. |
| [Create Post](actions/create-post.md) | create | Creates a new post in Canny. |
| [List Posts](actions/list-posts.md) | read | Retrieves all available posts from Canny. |
| [Retrieve Post](actions/retrieve-post.md) | read | Retrieves a single post from Canny. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in Canny. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Canny. |
| [List Tags](actions/list-tags.md) | read | Retrieves all available tags from Canny. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update User](actions/create-or-update-user.md) | update | Creates or updates a user in Canny. |
| [List Users](actions/list-users.md) | read | Retrieves all available users from Canny. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a single user from Canny. |

