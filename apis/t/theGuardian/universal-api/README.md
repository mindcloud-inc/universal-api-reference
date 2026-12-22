# <img src="https://images.mindcloud.co/apps/icons/the-guardian-icon_1776271695308.png" alt="The Guardian logo" width="28" height="28"> The Guardian: Universal API

Access The Guardian Open Platform to search and retrieve published Guardian content, metadata, tags, sections, editions, and individual items.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/theGuardian/latest
- **Category:** Website & App Building / CMS
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://open-platform.theguardian.com/documentation/
- **Vendor API docs:** https://open-platform.theguardian.com/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Editions](actions/list-editions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theGuardian/actions/list-editions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content By IDs](actions/get-content-by-ids.md) | read | Retrieves Guardian content items by ID. |
| [Search Content](actions/search-content.md) | read | Finds content in The Guardian with optional search filters. |

### Edition

| Action | Operation | Description |
| --- | --- | --- |
| [List Editions](actions/list-editions.md) | read | Finds matching editions in The Guardian. |

### Editors Pick

| Action | Operation | Description |
| --- | --- | --- |
| [Get Editors Picks](actions/get-editors-picks.md) | read | Retrieves editors' picks for a Guardian path. |
| [Get Home Editors Picks](actions/get-home-editors-picks.md) | read | Retrieves home-page editors' picks from The Guardian. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves a Guardian item by path. |
| [Get Next Items](actions/get-next-items.md) | read | Retrieves the next Guardian search results after an item. |

### Most Viewed Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Home Most Viewed](actions/get-home-most-viewed.md) | read | Retrieves home-page most-viewed content from The Guardian. |
| [Get Most Viewed](actions/get-most-viewed.md) | read | Retrieves most-viewed content for a Guardian path. |

### Related Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Related Content](actions/get-related-content.md) | read | Retrieves related content for a Guardian item. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [List Sections](actions/list-sections.md) | read | Finds matching sections in The Guardian. |

### Story Package Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story Package](actions/get-story-package.md) | read | Retrieves story package content for a Guardian item. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Finds matching tags in The Guardian. |

