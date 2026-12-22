# <img src="https://images.mindcloud.co/apps/icons/lobstrs_1776184377708.png" alt="lobst.rs logo" width="28" height="28"> lobst.rs: Universal API

Track Lobsters stories, comments, users, tags, and links

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lobstrs/latest
- **Category:** Marketing / Social Media
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lobste.rs
- **Vendor API docs:** https://lobste.rs/s/r9oskz/is_there_api_documentation_for_lobsters

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Find Stories by URL](actions/find-stories-by-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lobstrs/actions/find-stories-by-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://github.com/jemalloc/jemalloc/releases/tag/5.3.1"
  }
}'
```

## Actions (13)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from lobst.rs. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Find Stories by URL](actions/find-stories-by-url.md) | read | Finds stories in lobst.rs by URL. |
| [Get Story](actions/get-story.md) | read | Retrieves a story from lobst.rs. |
| [Get Story by Slug](actions/get-story-by-slug.md) | read | Retrieves a story from lobst.rs by slug. |
| [List Active Discussions](actions/list-active-discussions.md) | read | Retrieves active discussions from lobst.rs. |
| [List Hottest Stories](actions/list-hottest-stories.md) | read | Retrieves hottest stories from lobst.rs. |
| [List Newest Stories](actions/list-newest-stories.md) | read | Retrieves newest stories from lobst.rs. |
| [List Stories by Category](actions/list-stories-by-category.md) | read | Finds stories in lobst.rs by category. |
| [List Stories by Domain](actions/list-stories-by-domain.md) | read | Finds stories in lobst.rs by domain. |
| [List Stories by Tag](actions/list-stories-by-tag.md) | read | Finds stories in lobst.rs by tag. |
| [List User Stories](actions/list-user-stories.md) | read | Retrieves stories from lobst.rs by user. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from lobst.rs. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves a user profile from lobst.rs. |

