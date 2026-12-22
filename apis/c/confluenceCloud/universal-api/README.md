# <img src="https://images.mindcloud.co/apps/icons/confluence_1773349792413.png" alt="Confluence logo" width="28" height="28"> Confluence: Universal API

Create, update, and organize Confluence pages, spaces, and comments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/confluenceCloud/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.atlassian.com/software/confluence
- **Vendor API docs:** https://developer.atlassian.com/cloud/confluence/rest/v2/intro/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accessible Resources](actions/list-accessible-resources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/confluenceCloud/actions/list-accessible-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Accessible Resource

| Action | Operation | Description |
| --- | --- | --- |
| [List Accessible Resources](actions/list-accessible-resources.md) | read | Retrieves accessible Confluence sites for an OAuth app. |

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attachment](actions/get-attachment.md) | read | Retrieves an existing attachment from Confluence. |
| [List Attachments For Page](actions/list-attachments-for-page.md) | read | Retrieves attachments for a Confluence page. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment For Page](actions/create-attachment-for-page.md) | create | Creates a new attachment for a Confluence page. |

### Blog Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blog Post](actions/create-blog-post.md) | create | Creates a new blog post in Confluence. |
| [Delete Blog Post](actions/delete-blog-post.md) | delete | Deletes an existing blog post from Confluence. |
| [Get Blog Post](actions/get-blog-post.md) | read | Retrieves a blog post from Confluence. |
| [List Blog Posts](actions/list-blog-posts.md) | read | Retrieves a list of blog posts from Confluence. |
| [List Blog Posts In Space](actions/list-blog-posts-in-space.md) | read | Retrieves blog posts from a Confluence space. |
| [Update Blog Post](actions/update-blog-post.md) | update | Updates an existing blog post in Confluence. |

### Footer Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Footer Comment](actions/create-footer-comment.md) | create | Creates a new footer comment in Confluence. |
| [Delete Footer Comment](actions/delete-footer-comment.md) | delete | Deletes an existing footer comment from Confluence. |
| [Get Footer Comment](actions/get-footer-comment.md) | read | Retrieves a footer comment from Confluence. |
| [List Footer Comments](actions/list-footer-comments.md) | read | Retrieves a list of footer comments from Confluence. |
| [List Footer Comments For Page](actions/list-footer-comments-for-page.md) | read | Retrieves footer comments for a Confluence page. |
| [Update Footer Comment](actions/update-footer-comment.md) | update | Updates an existing footer comment in Confluence. |

### Inline Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Inline Comments For Page](actions/list-inline-comments-for-page.md) | read | Retrieves inline comments for a Confluence page. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels For Page](actions/list-labels-for-page.md) | read | Retrieves labels for a Confluence page. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in Confluence. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from Confluence. |
| [Get Page](actions/get-page.md) | read | Retrieves an existing page from Confluence. |
| [List Pages](actions/list-pages.md) | read | Retrieves a list of pages from Confluence. |
| [List Pages In Space](actions/list-pages-in-space.md) | read | Retrieves pages from a Confluence space. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Confluence. |
| [Update Page Title](actions/update-page-title.md) | update | Updates an existing page title in Confluence. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read | Retrieves an existing space from Confluence. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves a list of spaces from Confluence. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves an existing task from Confluence. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from Confluence. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Confluence. |

