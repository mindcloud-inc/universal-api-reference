# <img src="https://images.mindcloud.co/apps/icons/favicon-3_1773336522390.png" alt="Ghost logo" width="28" height="28"> Ghost: Universal API

Create, publish, and manage Ghost posts, members, and newsletters

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ghost/latest
- **Category:** Website & App Building / CMS
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ghost.org
- **Vendor API docs:** https://docs.ghost.org/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Posts](actions/list-posts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ghost/actions/list-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (28)

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Image](actions/upload-image.md) | create | Uploads an image to Ghost. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Create Member](actions/create-member.md) | create | Creates a new member in Ghost. |
| [List Members](actions/list-members.md) | read | Retrieves members from Ghost. |
| [Update Member](actions/update-member.md) | update | Updates an existing member in Ghost. |

### Newsletter

| Action | Operation | Description |
| --- | --- | --- |
| [Create Newsletter](actions/create-newsletter.md) | create | Creates a new newsletter in Ghost. |
| [List Newsletters](actions/list-newsletters.md) | read | Retrieves newsletters from Ghost. |
| [Update Newsletter](actions/update-newsletter.md) | update | Updates an existing newsletter in Ghost. |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offer](actions/create-offer.md) | create | Creates a new offer in Ghost. |
| [List Offers](actions/list-offers.md) | read | Retrieves offers from Ghost. |
| [Update Offer](actions/update-offer.md) | update | Updates an existing offer in Ghost. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Page](actions/copy-page.md) | create | Creates a copy of a page in Ghost. |
| [Create Page](actions/create-page.md) | create | Creates a new page in Ghost. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from Ghost. |
| [Get Page by ID](actions/get-page-by-id.md) | read | Retrieves a page from Ghost by ID. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from Ghost. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Ghost. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in Ghost. |
| [Delete Post](actions/delete-post.md) | delete | Deletes an existing post from Ghost. |
| [Get Post by ID](actions/get-post-by-id.md) | read | Retrieves a post from Ghost by ID. |
| [Get Post by Slug](actions/get-post-by-slug.md) | read | Retrieves a post from Ghost by slug. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Ghost. |
| [Publish Post](actions/publish-post.md) | update | Publishes a draft post in Ghost. |
| [Schedule Post](actions/schedule-post.md) | update | Schedules a post in Ghost. |
| [Update Post](actions/update-post.md) | update | Updates an existing post in Ghost. |

### Tier

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tier](actions/create-tier.md) | create | Creates a new tier in Ghost. |
| [List Tiers](actions/list-tiers.md) | read | Retrieves tiers from Ghost. |
| [Update Tier](actions/update-tier.md) | update | Updates an existing tier in Ghost. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Ghost. |

