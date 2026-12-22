# <img src="https://images.mindcloud.co/apps/icons/rijksmuseum_1777486383639.png" alt="Rijksmuseum logo" width="28" height="28"> Rijksmuseum: Universal API

Access public Rijksmuseum Data Services for collection search, linked object metadata, OAI-PMH harvesting, LDES collection metadata, and IIIF Change Discovery feeds. The official public endpoints do not require authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rijksmuseum/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://data.rijksmuseum.nl/
- **Vendor API docs:** https://data.rijksmuseum.nl/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Dublin Core Object Metadata](actions/get-dublin-core-object-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-dublin-core-object-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "metadataObjectId": "200107928"
  }
}'
```

## Actions (13)

### Collection Object Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Linked Art Object Metadata](actions/get-linked-art-object-metadata.md) | read |  |

### Collection Object Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Collection Objects](actions/search-collection-objects.md) | read |  |

### Dublin Core Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dublin Core Object Metadata](actions/get-dublin-core-object-metadata.md) | read |  |

### Iiif Change Discovery Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get IIIF Change Discovery Collection](actions/get-iiif-change-discovery-collection.md) | read |  |

### Iiif Change Discovery Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest IIIF Change Discovery Page](actions/get-latest-iiif-change-discovery-page.md) | read |  |

### Ldes Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get LDES Collection](actions/get-ldes-collection.md) | read |  |

### Metadata Representation

| Action | Operation | Description |
| --- | --- | --- |
| [List Metadata Representations](actions/list-metadata-representations.md) | read |  |

### Oai Identifier

| Action | Operation | Description |
| --- | --- | --- |
| [List OAI Identifiers](actions/list-oai-identifiers.md) | read |  |

### Oai Metadata Format

| Action | Operation | Description |
| --- | --- | --- |
| [List OAI Metadata Formats](actions/list-oai-metadata-formats.md) | read |  |

### Oai Pmh Repository

| Action | Operation | Description |
| --- | --- | --- |
| [Identify OAI PMH Repository](actions/identify-oai-pmh-repository.md) | read |  |

### Oai Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get OAI Record](actions/get-oai-record.md) | read |  |
| [List OAI Records](actions/list-oai-records.md) | read |  |

### Oai Set

| Action | Operation | Description |
| --- | --- | --- |
| [List OAI Sets](actions/list-oai-sets.md) | read |  |

