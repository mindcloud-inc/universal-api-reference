# <img src="https://images.mindcloud.co/apps/icons/storyscale_1775508756914.png" alt="Storyscale logo" width="28" height="28"> Storyscale: Universal API

Interactive product demo software for SaaS teams to create product tours, manage demo content, and engage prospects.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/storyscale/latest
- **Category:** Marketing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.storyscale.com
- **Vendor API docs:** https://prodapi.storyscale.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Experiences, Sequences, and Assets](actions/search-experiences-sequences-and-assets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/search-experiences-sequences-and-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (41)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access Token](actions/get-access-token.md) | read |  |

### Asset Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Asset Types](actions/list-asset-types.md) | read |  |

### Experience

| Action | Operation | Description |
| --- | --- | --- |
| [Add Sequence To Experience](actions/add-sequence-to-experience.md) | update |  |
| [Create Experience](actions/create-experience.md) | create |  |
| [Delete Experience](actions/delete-experience.md) | delete |  |
| [Get Experience](actions/get-experience.md) | read |  |
| [List All Experiences](actions/list-all-experiences.md) | read |  |
| [List Experiences](actions/list-experiences.md) | read |  |
| [List Experiences with Filters](actions/list-experiences-with-filters.md) | read |  |
| [List Sequence Experiences](actions/list-sequence-experiences.md) | read |  |
| [Update Experience](actions/update-experience.md) | update |  |

### Experience Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Experience Types](actions/list-experience-types.md) | read |  |

### Library Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Create Library Asset](actions/create-library-asset.md) | create |  |
| [Delete Library Asset](actions/delete-library-asset.md) | delete |  |
| [Get Library Asset](actions/get-library-asset.md) | read |  |
| [List Library Assets](actions/list-library-assets.md) | read |  |
| [Search Library Assets](actions/search-library-assets.md) | read |  |
| [Update Library Asset](actions/update-library-asset.md) | update |  |
| [Update Library Asset Tags](actions/update-library-asset-tags.md) | update |  |

### Platform Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Platform Tags](actions/list-platform-tags.md) | read |  |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Experiences, Sequences, and Assets](actions/search-experiences-sequences-and-assets.md) | read |  |

### Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Add Assets To Sequences](actions/add-assets-to-sequences.md) | update |  |
| [Create Sequence](actions/create-sequence.md) | create |  |
| [Delete Sequence](actions/delete-sequence.md) | delete |  |
| [Get Sequence](actions/get-sequence.md) | read |  |
| [List All Sequences](actions/list-all-sequences.md) | read |  |
| [List Sequences](actions/list-sequences.md) | read |  |
| [Update Sequence](actions/update-sequence.md) | update |  |

### Style Guide

| Action | Operation | Description |
| --- | --- | --- |
| [Create Style Guide](actions/create-style-guide.md) | create |  |
| [Delete Style Guide](actions/delete-style-guide.md) | delete |  |
| [Get Style Guide](actions/get-style-guide.md) | read |  |
| [List Style Guides](actions/list-style-guides.md) | read |  |
| [Update Style Guide](actions/update-style-guide.md) | update |  |

### Target Audience Segment

| Action | Operation | Description |
| --- | --- | --- |
| [List Target Audience Segments](actions/list-target-audience-segments.md) | read |  |

### Tour

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Tour](actions/clone-tour.md) | create |  |
| [Create Tour](actions/create-tour.md) | create |  |
| [Delete Tour](actions/delete-tour.md) | delete |  |
| [Get Tour](actions/get-tour.md) | read |  |
| [List Tours](actions/list-tours.md) | read |  |
| [Publish Tour](actions/publish-tour.md) | update |  |
| [Update Tour](actions/update-tour.md) | update |  |

