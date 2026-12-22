# <img src="https://images.mindcloud.co/apps/icons/blog-in_1775234167654.png" alt="BlogIn logo" width="28" height="28"> BlogIn: Universal API

Share internal news, knowledge, and updates across your company

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/blogIn/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.blogin.co
- **Vendor API docs:** https://blogin.co/api/rest/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Members](actions/list-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in BlogIn. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from BlogIn. |
| [Get Category](actions/get-category.md) | read | Retrieves a specific category from BlogIn. |
| [List Categories](actions/list-categories.md) | read | Retrieves all categories from BlogIn. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in BlogIn. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create | Creates a new member in BlogIn. |
| [Delete Member](actions/delete-member.md) | delete | Deletes an existing member from BlogIn. |
| [Get Member](actions/get-member.md) | read | Retrieves a specific member from BlogIn. |
| [List Members](actions/list-members.md) | read | Retrieves all members from BlogIn. |
| [Update Member](actions/update-member.md) | update | Updates an existing member in BlogIn. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in BlogIn. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from BlogIn. |
| [Get Page](actions/get-page.md) | read | Retrieves a specific page from BlogIn. |
| [List Pages](actions/list-pages.md) | read | Retrieves all pages from BlogIn. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in BlogIn. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in BlogIn. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from BlogIn. |
| [Get Post](actions/get-post.md) | read | Retrieves a specific post from BlogIn. |
| [List Posts](actions/list-posts.md) | read | Retrieves all posts from BlogIn. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in BlogIn. |

### Post Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Post Comment](actions/add-post-comment.md) | create | Adds a comment to a BlogIn post. |
| [Delete Post Comment](actions/delete-post-comment.md) | delete | Deletes a comment from a BlogIn post. |
| [List Post Comments](actions/list-post-comments.md) | read | Retrieves comments for a BlogIn post. |
| [Update Post Comment](actions/update-post-comment.md) | update | Updates a comment on a BlogIn post. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds matching content in BlogIn by search terms. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves all tags from BlogIn. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Team](actions/delete-team.md) | delete | Deletes an existing team from BlogIn. |
| [Get Team](actions/get-team.md) | read | Retrieves a specific team from BlogIn. |
| [List Teams](actions/list-teams.md) | read | Retrieves all teams from BlogIn. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in BlogIn. |

