# <img src="https://images.mindcloud.co/apps/icons/wallsio_1774877375202.png" alt="Walls.io logo" width="28" height="28"> Walls.io: Universal API

Manage Walls.io wall content and moderation via the Walls.io API, including posts, analytics, ads, and user moderation controls.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wallsio/latest
- **Category:** Marketing / Social Media
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://walls.io
- **Vendor API docs:** https://github.com/DieSocialisten/Walls.io-API-Docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Posts](actions/list-posts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wallsio/actions/list-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Ad

| Action | Operation | Description |
| --- | --- | --- |
| [List Ads](actions/list-ads.md) | read | Retrieves sponsored posts from Walls.io. |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Post Spam](actions/clear-post-spam.md) | update | Clears a post spam status in Walls.io. |
| [Create Hidden Post](actions/create-hidden-post.md) | create | Creates a new hidden post in Walls.io. |
| [Create Image Post](actions/create-image-post.md) | create | Creates a new image post in Walls.io. |
| [Create Pinned Post](actions/create-pinned-post.md) | create | Creates a new pinned post in Walls.io. |
| [Create Scheduled Post](actions/create-scheduled-post.md) | create | Creates a new scheduled post in Walls.io. |
| [Create Text Post](actions/create-text-post.md) | create | Creates a new text post in Walls.io. |
| [Get Post](actions/get-post.md) | read | Retrieves a post from Walls.io by post ID. |
| [Get Post Analytics](actions/get-post-analytics.md) | read | Retrieves post counts by network from Walls.io. |
| [Get Post Analytics By Type](actions/get-post-analytics-by-type.md) | read | Retrieves post counts for selected post types from Walls.io. |
| [Get Post With Source](actions/get-post-with-source.md) | read | Retrieves a post with source details from Walls.io. |
| [List Changed Pinned Posts](actions/list-changed-pinned-posts.md) | read | Retrieves pinned posts updated since a timestamp from Walls.io. |
| [List Changed Posts](actions/list-changed-posts.md) | read | Retrieves posts updated since a timestamp from Walls.io. |
| [List Changed Posts By Language](actions/list-changed-posts-by-language.md) | read | Finds updated posts in Walls.io by language. |
| [List Changed Posts By Media Type](actions/list-changed-posts-by-media-type.md) | read | Finds updated posts in Walls.io by media type. |
| [List Changed Posts By Type](actions/list-changed-posts-by-type.md) | read | Finds updated posts in Walls.io by post type. |
| [List Pinned Posts](actions/list-pinned-posts.md) | read | Retrieves pinned posts from Walls.io. |
| [List Posts](actions/list-posts.md) | read | Retrieves posts from Walls.io. |
| [List Posts After ID](actions/list-posts-after-id.md) | read | Finds posts in Walls.io after a post ID. |
| [List Posts Before ID](actions/list-posts-before-id.md) | read | Finds posts in Walls.io before a post ID. |
| [List Posts By Language](actions/list-posts-by-language.md) | read | Finds posts in Walls.io by language. |
| [List Posts By Media Type](actions/list-posts-by-media-type.md) | read | Finds posts in Walls.io by media type. |
| [List Posts By Type](actions/list-posts-by-type.md) | read | Finds posts in Walls.io by post type. |
| [List Posts With Source](actions/list-posts-with-source.md) | read | Retrieves posts with source details from Walls.io. |
| [Pin Post](actions/pin-post.md) | update | Pins a post in Walls.io. |
| [Report Post Spam](actions/report-post-spam.md) | update | Reports a post as spam in Walls.io. |
| [Unpin Post](actions/unpin-post.md) | update | Unpins a post in Walls.io. |
| [Update Post Language](actions/update-post-language.md) | update | Updates a post language in Walls.io. |
| [Update Post Visibility](actions/update-post-visibility.md) | update | Updates a post visibility status in Walls.io. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Analytics](actions/get-user-analytics.md) | read | Retrieves unique user counts by network from Walls.io. |
| [Get User Analytics By Type](actions/get-user-analytics-by-type.md) | read | Retrieves unique user counts for selected post types from Walls.io. |

