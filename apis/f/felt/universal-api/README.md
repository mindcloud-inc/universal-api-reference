# <img src="https://images.mindcloud.co/apps/icons/felt_1776279397942.png" alt="Felt logo" width="28" height="28"> Felt: Universal API

Create, share, and collaborate on maps

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/felt/latest
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://felt.com
- **Vendor API docs:** https://developers.felt.com/rest-api/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/felt/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Custom Export Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check Custom Export Status](actions/check-custom-export-status.md) | read | Retrieves custom layer export status from Felt. |

### Custom Layer Export

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Layer Export](actions/create-custom-layer-export.md) | create | Creates a custom layer export in Felt. |

### Duplicated Layer

| Action | Operation | Description |
| --- | --- | --- |
| [Duplicate Map Layers](actions/duplicate-map-layers.md) | create | Creates duplicated map layers in Felt. |

### Embed Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create An Embed Token](actions/create-an-embed-token.md) | create | Creates a short-lived embed token in Felt. |

### Layer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Layer From Data Source](actions/add-layer-from-data-source.md) | create | Creates a map layer from a data source in Felt. |
| [Get Map Layer](actions/get-map-layer.md) | read | Retrieves a map layer from Felt. |
| [List Map Layers](actions/list-map-layers.md) | read | Retrieves map layers from Felt. |
| [Upload Map Layer](actions/upload-map-layer.md) | create | Uploads a new map layer to Felt. |

### Layer Export Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Layer Export Link](actions/create-layer-export-link.md) | read | Retrieves a layer export link from Felt. |

### Library Layer

| Action | Operation | Description |
| --- | --- | --- |
| [List Library Layers](actions/list-library-layers.md) | read | Retrieves library layers from Felt. |

### Map

| Action | Operation | Description |
| --- | --- | --- |
| [Create Map](actions/create-map.md) | create | Creates a new map in Felt. |
| [Delete Map](actions/delete-map.md) | delete | Deletes an existing map from Felt. |
| [Duplicate Map](actions/duplicate-map.md) | create | Creates a duplicate of a map in Felt. |
| [Get Map](actions/get-map.md) | read | Retrieves a map from Felt. |
| [Move Map](actions/move-map.md) | update | Moves a map to another location in Felt. |
| [Update Map](actions/update-map.md) | update | Updates an existing map in Felt. |

### Map Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Export Map Comments](actions/export-map-comments.md) | read | Retrieves exported map comments from Felt. |

### Map Element

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Map Elements](actions/create-or-update-map-elements.md) | update | Creates or updates map elements in Felt. |
| [List Map Elements](actions/list-map-elements.md) | read | Retrieves map elements from Felt. |

### Map Element Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Map Element Groups](actions/create-or-update-map-element-groups.md) | update | Creates or updates map element groups in Felt. |
| [Get Map Element Group](actions/get-map-element-group.md) | read | Retrieves a map element group from Felt. |
| [List Map Element Groups](actions/list-map-element-groups.md) | read | Retrieves map element groups from Felt. |

### Map Layer

| Action | Operation | Description |
| --- | --- | --- |
| [Update Map Layer](actions/update-map-layer.md) | update | Updates an existing map layer in Felt. |

### Map Layer Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Map Layer Group](actions/get-map-layer-group.md) | read | Retrieves a map layer group from Felt. |
| [List Map Layer Groups](actions/list-map-layer-groups.md) | read | Retrieves map layer groups from Felt. |
| [Update Map Layer Group](actions/update-map-layer-group.md) | update | Updates an existing map layer group in Felt. |

### Map Layer Style

| Action | Operation | Description |
| --- | --- | --- |
| [Update Layer Style](actions/update-layer-style.md) | update | Updates a map layer style in Felt. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Felt. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Felt. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Felt. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Felt. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Felt. |

### Published Layer

| Action | Operation | Description |
| --- | --- | --- |
| [Publish Map Layer](actions/publish-map-layer.md) | create | Publishes a map layer to Felt's library. |

### Published Layer Group

| Action | Operation | Description |
| --- | --- | --- |
| [Publish Map Layer Group](actions/publish-map-layer-group.md) | create | Publishes a map layer group to Felt's library. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a new data source in Felt. |
| [Delete Source](actions/delete-source.md) | delete | Deletes an existing data source from Felt. |
| [Get Source](actions/get-source.md) | read | Retrieves a data source from Felt. |
| [List Sources](actions/list-sources.md) | read | Retrieves data sources from Felt. |
| [Sync Source](actions/sync-source.md) | update | Syncs a data source in Felt. |
| [Update Source](actions/update-source.md) | update | Updates an existing data source in Felt. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user's profile from Felt. |

