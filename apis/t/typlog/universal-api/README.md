# <img src="https://images.mindcloud.co/apps/icons/typlog_1774976080844.png" alt="Typlog logo" width="28" height="28"> Typlog: Universal API

Typlog is a blogging and podcast hosting platform for managing sites, posts, episodes, pages, subscribers, metrics, and webhooks through the Typlog API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/typlog/latest
- **Category:** Website & App Building / CMS
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://typlog.com
- **Vendor API docs:** https://api.typlog.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typlog/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Author

| Action | Operation | Description |
| --- | --- | --- |
| [Get Author](actions/get-author.md) | read | Retrieves a Typlog author by ID. |
| [List Authors](actions/list-authors.md) | read | Retrieves authors from Typlog. |

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Save Page Content](actions/save-page-content.md) | update | Saves content for a Typlog page. |
| [Save Post Content](actions/save-post-content.md) | update | Saves content for a Typlog post. |

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [Create Episode](actions/create-episode.md) | create | Creates a new episode in Typlog. |
| [Get Episode](actions/get-episode.md) | read | Retrieves a Typlog episode by ID. |
| [List Episodes](actions/list-episodes.md) | read | Retrieves episodes from Typlog. |
| [Save Episode Content](actions/save-episode-content.md) | update | Saves content for a Typlog episode. |
| [Set Episode Status](actions/set-episode-status.md) | update | Updates the status of a Typlog episode. |
| [Update Episode](actions/update-episode.md) | update |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in Typlog. |
| [Get Page](actions/get-page.md) | read | Retrieves a Typlog page by ID. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from Typlog. |
| [Update Page](actions/update-page.md) | update |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Create Post](actions/create-post.md) | create | Creates a new post in Typlog. |
| [Get Post](actions/get-post.md) | read | Retrieves a Typlog post by ID. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Typlog. |
| [Update Post](actions/update-post.md) | update |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site](actions/get-site.md) | read | Retrieves a Typlog site by ID. |
| [List Sites](actions/list-sites.md) | read | Retrieves sites from Typlog. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Set Page Status](actions/set-page-status.md) | update | Updates the status of a Typlog page. |
| [Set Post Status](actions/set-post-status.md) | update | Updates the status of a Typlog post. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a Typlog tag by ID. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Typlog. |

