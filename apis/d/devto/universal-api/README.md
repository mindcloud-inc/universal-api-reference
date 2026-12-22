# <img src="https://images.mindcloud.co/apps/icons/devto_1776273317960.png" alt="Dev.to logo" width="28" height="28"> Dev.to: Universal API

Publish and manage DEV Community articles, read public content, inspect users and organizations, and work with comments, tags, reactions, reading lists, podcasts, and videos through the Forem API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/devto/latest
- **Category:** Marketing / Social Media
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dev.to
- **Vendor API docs:** https://developers.forem.com/api/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devto/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comment](actions/get-comment.md) | read | Retrieves a Dev.to comment and its descendant comments by ID. |
| [List Article Comments](actions/list-article-comments.md) | read | Lists threaded comments for a Dev.to article or podcast episode. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Article](actions/get-article.md) | read | Retrieves a published Dev.to article by ID. |
| [Get Article By Path](actions/get-article-by-path.md) | read | Retrieves a published Dev.to article by username and slug path. |
| [List All My Articles](actions/list-all-my-articles.md) | read | Lists all Dev.to articles for the authenticated user. |
| [List Latest Articles](actions/list-latest-articles.md) | read | Lists published Dev.to articles sorted by newest publish date. |
| [List My Articles](actions/list-my-articles.md) | read | Lists the authenticated user's published Dev.to articles. |
| [List My Draft Articles](actions/list-my-draft-articles.md) | read | Lists the authenticated user's unpublished Dev.to articles. |
| [List My Published Articles](actions/list-my-published-articles.md) | read | Lists the authenticated user's published Dev.to articles. |
| [List Organization Articles](actions/list-organization-articles.md) | read | Lists articles for a Dev.to organization. |
| [List Published Articles](actions/list-published-articles.md) | read | Lists published articles in Dev.to. |
| [List Reading List](actions/list-reading-list.md) | read | Lists articles saved to the authenticated user's Dev.to reading list. |
| [Publish Article](actions/publish-article.md) | create | Publishes a new article in Dev.to. |
| [Unpublish Article](actions/unpublish-article.md) | update | Unpublishes a Dev.to article by ID. |
| [Update Article](actions/update-article.md) | update | Updates an existing Dev.to article by ID. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves a Dev.to organization by username. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Reaction](actions/create-reaction.md) | create | Creates a reaction to an article, comment, or user in Dev.to. |
| [Toggle Reaction](actions/toggle-reaction.md) | update | Toggles the authenticated user's reaction to an article, comment, or user in Dev.to. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Followed Tags](actions/list-followed-tags.md) | read | Lists the tags followed by the authenticated Dev.to user. |
| [List Tags](actions/list-tags.md) | read | Lists tags that can be used on Dev.to articles. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated Dev.to user. |
| [Get User](actions/get-user.md) | read | Retrieves a Dev.to user by ID or username. |
| [List Followers](actions/list-followers.md) | read | Lists the followers of the authenticated Dev.to user. |
| [List Organization Users](actions/list-organization-users.md) | read | Lists users in a Dev.to organization. |

