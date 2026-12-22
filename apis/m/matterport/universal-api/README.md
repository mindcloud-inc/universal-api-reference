# <img src="https://images.mindcloud.co/apps/icons/matterport_1776278486795.png" alt="Matterport logo" width="28" height="28"> Matterport: Universal API

Access Matterport's GraphQL APIs for searching spaces, reading model details, managing model metadata, and working with model assets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/matterport/latest
- **Category:** Support / Field Service
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://matterport.com
- **Vendor API docs:** https://matterport.github.io/showcase-sdk/api_home.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matterport/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Bundles](actions/get-model-bundles.md) | read | Retrieves add-on bundles from a Matterport model. |
| [Get Model Details](actions/get-model-details.md) | read | Retrieves details for a Matterport model. |
| [List Models](actions/list-models.md) | read | Retrieves models from your Matterport account. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Image](actions/get-model-image.md) | read | Retrieves image details for a Matterport model. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Labels](actions/get-model-labels.md) | read | Retrieves labels from a Matterport model. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Floors](actions/get-model-floors.md) | read | Retrieves floors from a Matterport model. |
| [Get Model Geo Coordinates](actions/get-model-geo-coordinates.md) | read | Retrieves geo coordinates for a Matterport model. |
| [Get Model Locations](actions/get-model-locations.md) | read | Retrieves anchor locations from a Matterport model. |
| [Get Model Pano Locations](actions/get-model-pano-locations.md) | read | Retrieves panoramic image locations from a Matterport model. |
| [Get Model Rooms](actions/get-model-rooms.md) | read | Retrieves rooms from a Matterport model. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Notes](actions/get-model-notes.md) | read | Retrieves notes from a Matterport model. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Access](actions/get-model-access.md) | read | Retrieves access details for a Matterport model. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [GraphQL Query](actions/graph-ql-query.md) | read | Makes an authenticated GraphQL request to Matterport. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Mattertags](actions/get-model-mattertags.md) | read | Retrieves Mattertags from a Matterport model. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Measurement Paths](actions/get-model-measurement-paths.md) | read | Retrieves measurement paths from a Matterport model. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Uploaders](actions/get-model-uploaders.md) | read | Retrieves uploader details for a Matterport model. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get Model Views](actions/get-model-views.md) | read | Retrieves saved views from a Matterport model. |

