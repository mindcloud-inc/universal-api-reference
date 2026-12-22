# <img src="https://images.mindcloud.co/apps/icons/c-dccontent-services_1777562763789.png" alt="CDC Content Services logo" width="28" height="28"> CDC Content Services: Universal API

Access CDC Content Services resources, including syndicated media, topics, tags, audiences, languages, organizations, and source metadata from the public CDC Content Services API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cDCContentServices/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tools.cdc.gov/api/docs/info.aspx
- **Vendor API docs:** https://tools.cdc.gov/api/docs/info.aspx

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Media](actions/get-media.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/get-media/run" \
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

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from CDC Content Services. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves languages from CDC Content Services. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media](actions/get-media.md) | read | Retrieves media from CDC Content Services by ID. |
| [List Media](actions/list-media.md) | read | Retrieves media from CDC Content Services. |
| [List Media By Tag](actions/list-media-by-tag.md) | read | Retrieves media by tag from CDC Content Services. |

### Media Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Content](actions/get-media-content.md) | read | Retrieves media content from CDC Content Services. |

### Media Embed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Embed Code](actions/get-media-embed-code.md) | read | Retrieves media embed code from CDC Content Services. |

### Media Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Media Types](actions/list-media-types.md) | read | Retrieves media types from CDC Content Services. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from CDC Content Services. |

### Organization Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Types](actions/list-organization-types.md) | read | Retrieves organization types from CDC Content Services. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from CDC Content Services. |

### Syndicated Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Media Syndication](actions/get-media-syndication.md) | read | Retrieves media syndication details from CDC Content Services. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from CDC Content Services. |
| [List Related Tags](actions/list-related-tags.md) | read | Retrieves related tags from CDC Content Services. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from CDC Content Services. |

### Tag Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Tag Types](actions/list-tag-types.md) | read | Retrieves tag types from CDC Content Services. |

### Topic

| Action | Operation | Description |
| --- | --- | --- |
| [List Topics](actions/list-topics.md) | read | Retrieves topics from CDC Content Services. |

