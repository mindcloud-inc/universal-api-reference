# <img src="https://images.mindcloud.co/apps/icons/centers-for-disease-control-and-prevention_1776359311904.png" alt="Centers for Disease Control and Prevention logo" width="28" height="28"> Centers for Disease Control and Prevention: Universal API

Search and retrieve CDC public health content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/centersForDiseaseControlAndPrevention/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cdc.gov
- **Vendor API docs:** https://tools.cdc.gov/api/docs/info.aspx

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Media](actions/get-media.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centersForDiseaseControlAndPrevention/actions/get-media/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": 1
  }
}'
```

## Actions (17)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from CDC Content Services. |
| [List Topics](actions/list-topics.md) | read | Retrieves topics from CDC Content Services. |

### Creative Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media](actions/get-media.md) | read | Retrieves media from CDC Content Services by ID. |
| [Get Media Content](actions/get-media-content.md) | read | Retrieves media content from CDC Content Services. |
| [Get Media Embed Code](actions/get-media-embed-code.md) | read | Retrieves media embed code from CDC Content Services. |
| [Get Media Syndicated HTML](actions/get-media-syndicated-html.md) | read | Retrieves syndicated HTML for media from CDC Content Services. |
| [List Media By Tag](actions/list-media-by-tag.md) | read | Retrieves media by tag from CDC Content Services. |
| [List Media Types](actions/list-media-types.md) | read | Retrieves media types from CDC Content Services. |
| [Search Media](actions/search-media.md) | read | Finds media in CDC Content Services. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Types](actions/list-organization-types.md) | read | Retrieves organization types from CDC Content Services. |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from CDC Content Services. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from CDC Content Services. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from CDC Content Services. |
| [List Related Tags](actions/list-related-tags.md) | read | Retrieves related tags from CDC Content Services. |
| [List Tag Types](actions/list-tag-types.md) | read | Retrieves tag types from CDC Content Services. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from CDC Content Services. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves languages from CDC Content Services. |

