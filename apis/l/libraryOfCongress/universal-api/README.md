# <img src="https://images.mindcloud.co/apps/icons/library-of-congress_1776429790794.png" alt="Library of Congress logo" width="28" height="28"> Library of Congress: Universal API

Search and retrieve public Library of Congress collections, items, resources, and collection metadata through the official loc.gov JSON/YAML API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/libraryOfCongress/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.loc.gov/
- **Vendor API docs:** https://www.loc.gov/apis/json-and-yaml/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Collection](actions/get-collection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/get-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionSlug": "string"
  }
}'
```

## Actions (31)

### 3d Object

| Action | Operation | Description |
| --- | --- | --- |
| [Search 3D Objects](actions/search3d-objects.md) | read | Finds 3D objects in Library of Congress. |

### Audio Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Search Audio Recordings](actions/search-audio-recordings.md) | read | Finds audio recordings in Library of Congress. |

### Book

| Action | Operation | Description |
| --- | --- | --- |
| [Search Books](actions/search-books.md) | read | Finds books in Library of Congress. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read | Retrieves a Library of Congress digital collection. |
| [List Collections](actions/list-collections.md) | read | Retrieves Library of Congress digital collections. |

### Collection Facets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Facets](actions/get-collection-facets.md) | read | Retrieves facets for a Library of Congress collection. |

### Collection Pagination

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Pagination](actions/get-collection-pagination.md) | read | Retrieves pagination for a Library of Congress collection. |

### Film Or Video

| Action | Operation | Description |
| --- | --- | --- |
| [Search Film and Videos](actions/search-film-and-videos.md) | read | Finds films and videos in Library of Congress. |

### Item Citation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Citation](actions/get-item-citation.md) | read | Retrieves citation formats for a Library of Congress item. |

### Item Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Metadata](actions/get-item-metadata.md) | read | Retrieves metadata for a Library of Congress item. |

### Item Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item Resources](actions/get-item-resources.md) | read | Retrieves resources for a Library of Congress item. |

### Library Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Results](actions/get-collection-results.md) | read | Retrieves results from a Library of Congress collection. |
| [Get Item](actions/get-item.md) | read | Retrieves a Library of Congress item. |
| [Search All Content](actions/search-all-content.md) | read | Finds content across Library of Congress by keyword. |
| [Search Collection Items](actions/search-collection-items.md) | read | Finds items in a Library of Congress collection. |

### Manuscript

| Action | Operation | Description |
| --- | --- | --- |
| [Search Manuscripts](actions/search-manuscripts.md) | read | Finds manuscripts in Library of Congress. |

### Map

| Action | Operation | Description |
| --- | --- | --- |
| [Search Maps](actions/search-maps.md) | read | Finds maps in Library of Congress. |

### Newspaper

| Action | Operation | Description |
| --- | --- | --- |
| [Search Newspapers](actions/search-newspapers.md) | read | Finds newspapers in Library of Congress. |

### Notated Music

| Action | Operation | Description |
| --- | --- | --- |
| [Search Notated Music](actions/search-notated-music.md) | read | Finds notated music in Library of Congress. |

### Periodical

| Action | Operation | Description |
| --- | --- | --- |
| [Search Periodicals](actions/search-periodicals.md) | read | Finds periodicals in Library of Congress. |

### Personal Narrative

| Action | Operation | Description |
| --- | --- | --- |
| [Search Personal Narratives](actions/search-personal-narratives.md) | read | Finds personal narratives in Library of Congress. |

### Photo Or Print

| Action | Operation | Description |
| --- | --- | --- |
| [Search Photos](actions/search-photos.md) | read | Finds photos, prints, and drawings in Library of Congress. |

### Related Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Related Resources](actions/get-resource-related-resources.md) | read | Retrieves related resources for a Library of Congress resource. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource](actions/get-resource.md) | read | Retrieves a Library of Congress resource. |

### Resource Citation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Citation](actions/get-resource-citation.md) | read | Retrieves citation formats for a Library of Congress resource. |

### Resource Details

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Details](actions/get-resource-details.md) | read | Retrieves details for a Library of Congress resource. |

### Resource Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Page](actions/get-resource-page.md) | read | Retrieves page data for a Library of Congress resource. |

### Resource Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Segments](actions/get-resource-segments.md) | read | Retrieves segments for a Library of Congress resource. |

### Software Or E-resource

| Action | Operation | Description |
| --- | --- | --- |
| [Search Software and E-Resources](actions/search-software-and-e-resources.md) | read | Finds software and e-resources in Library of Congress. |

### Sound Recording

| Action | Operation | Description |
| --- | --- | --- |
| [Search Sound Recordings](actions/search-sound-recordings.md) | read | Finds sound recordings in Library of Congress. |

### Web Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Search Web Archives](actions/search-web-archives.md) | read | Finds web archives in Library of Congress. |

