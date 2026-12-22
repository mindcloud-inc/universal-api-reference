# <img src="https://images.mindcloud.co/apps/icons/unicorn_1775492523990.png" alt="Unicorn logo" width="28" height="28"> Unicorn: Universal API

Unicorn Platform is an AI website builder that helps founders quickly create websites, blogs, directories, and landing pages without design or development skills.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unicorn/latest
- **Category:** Marketing
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://unicornplatform.com
- **Vendor API docs:** https://help.unicornplatform.com/en/category/api-1dkmw9e/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Blog Posts](actions/list-blog-posts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unicorn/actions/list-blog-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subdomain": "your-blog-subdomain"
  }
}'
```

## Actions (4)

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blog Post](actions/create-blog-post.md) | create | Creates a blog post in Unicorn. |
| [Delete Blog Post](actions/delete-blog-post.md) | delete | Deletes an existing blog post from Unicorn. |
| [List Blog Posts](actions/list-blog-posts.md) | read | Retrieves published blog posts from Unicorn. |
| [Update Blog Post](actions/update-blog-post.md) | update | Updates an existing blog post in Unicorn. |

