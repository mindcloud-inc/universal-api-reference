# <img src="https://images.mindcloud.co/apps/icons/typeflo_1775747289979.png" alt="Typeflo logo" width="28" height="28"> Typeflo: Universal API

Manage Typeflo content and retrieve posts, pages, authors, categories, tags

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/typeflo/latest
- **Category:** Website & App Building / CMS
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://typeflo.io
- **Vendor API docs:** https://typeflo.io/knowledge-base/category/headless-cms

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Authors](actions/list-authors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typeflo/actions/list-authors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get Author](actions/get-author.md) | read | Retrieves an author profile from Typeflo. |
| [Get Author By Slug](actions/get-author-by-slug.md) | read | Retrieves an author profile from Typeflo by slug. |
| [List Authors](actions/list-authors.md) | read | Retrieves author profiles from the Typeflo site. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Typeflo. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from Typeflo. |
| [Get Category](actions/get-category.md) | read | Retrieves a content category from Typeflo. |
| [Get Category By Slug](actions/get-category-by-slug.md) | read | Retrieves a category from Typeflo by slug. |
| [List Categories](actions/list-categories.md) | read | Retrieves content categories from the Typeflo site. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in Typeflo. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page](actions/get-page.md) | read | Retrieves a static page from Typeflo. |
| [Get Page By Slug](actions/get-page-by-slug.md) | read | Retrieves a static page from Typeflo by slug. |
| [List Pages](actions/list-pages.md) | read | Retrieves static site pages from Typeflo. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in Typeflo. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from Typeflo. |
| [Get Post](actions/get-post.md) | read | Retrieves a published post from Typeflo. |
| [Get Post By Slug](actions/get-post-by-slug.md) | read | Retrieves a published post from Typeflo by slug. |
| [List Posts](actions/list-posts.md) | read | Retrieves published blog posts from Typeflo. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in Typeflo. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Typeflo. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from Typeflo. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a content tag from Typeflo. |
| [Get Tag By Slug](actions/get-tag-by-slug.md) | read | Retrieves a tag from Typeflo by slug. |
| [List Tags](actions/list-tags.md) | read | Retrieves content tags from the Typeflo site. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in Typeflo. |

