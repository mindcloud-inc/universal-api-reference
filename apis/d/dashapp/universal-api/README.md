# <img src="https://images.mindcloud.co/apps/icons/dashapp_1774538404984.png" alt="Dash.app logo" width="28" height="28"> Dash.app: Universal API

Manage digital assets, metadata, users, collections, and portals

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dashapp/latest
- **Category:** Content & Files / Storage
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dash.app
- **Vendor API docs:** https://api-docs.dash.app/dash/openapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashapp/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Dash.app. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Search Collections](actions/search-collections.md) | read | Finds collections in Dash.app by search criteria. |

### Corebook Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Corebook Settings](actions/get-corebook-settings.md) | read | Retrieves Corebook settings from your Dash.app account. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Field](actions/get-field.md) | read | Retrieves a metadata field from Dash.app by ID. |

### Field Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get Field Views](actions/get-field-views.md) | read | Retrieves field views from your Dash.app account. |

### Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fields](actions/get-fields.md) | read | Retrieves metadata fields from your Dash.app account. |

### Folder Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder Settings](actions/get-folder-settings.md) | read | Retrieves folder settings from your Dash.app account. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read | Retrieves a group from Dash.app by ID. |

### Grouped Preset Transformations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Grouped Preset Transformations](actions/get-grouped-preset-transformations.md) | read | Retrieves grouped preset transformations from Dash.app. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Groups](actions/get-groups.md) | read | Retrieves groups from your Dash.app account. |

### Portal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Portal](actions/create-portal.md) | create | Creates a new portal in Dash.app. |
| [Get Portal](actions/get-portal.md) | read | Retrieves a portal from Dash.app by ID. |

### Portals

| Action | Operation | Description |
| --- | --- | --- |
| [Search Portals](actions/search-portals.md) | read | Finds portals in Dash.app by search criteria. |

### Preset Transformations

| Action | Operation | Description |
| --- | --- | --- |
| [Search Preset Transformations](actions/search-preset-transformations.md) | read | Finds preset transformations in Dash.app by search criteria. |

### Saved Search

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saved Search](actions/create-saved-search.md) | create | Creates a new saved search in Dash.app. |
| [Get Saved Search](actions/get-saved-search.md) | read | Retrieves a saved search from Dash.app by ID. |

### Saved Searches

| Action | Operation | Description |
| --- | --- | --- |
| [Search Saved Searches](actions/search-saved-searches.md) | read | Finds saved searches in Dash.app by search criteria. |

### Search Filter View

| Action | Operation | Description |
| --- | --- | --- |
| [Get Search Filter View](actions/get-search-filter-view.md) | read | Retrieves the search filter view from Dash.app. |

### Themes

| Action | Operation | Description |
| --- | --- | --- |
| [Search Themes](actions/search-themes.md) | read | Finds themes in Dash.app by search criteria. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Asset Share](actions/create-asset-share.md) | create | Creates a new asset share in Dash.app. |
| [Delete Asset Share](actions/delete-asset-share.md) | delete | Deletes an existing asset share from Dash.app. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from Dash.app by ID. |
| [Get Asset Files](actions/get-asset-files.md) | read | Retrieves files for an asset from Dash.app. |
| [Get Asset Share](actions/get-asset-share.md) | read | Retrieves an asset share from Dash.app by ID. |
| [Get Field Option](actions/get-field-option.md) | read | Retrieves a field option from Dash.app by ID. |
| [Search Asset Download Events](actions/search-asset-download-events.md) | read | Finds asset download events in Dash.app by search criteria. |
| [Search Assets](actions/search-assets.md) | read | Finds assets in Dash.app by search criteria. |
| [Search Field Options](actions/search-field-options.md) | read | Finds field options in Dash.app by search criteria. |
| [Update Asset Share](actions/update-asset-share.md) | update | Updates an existing asset share in Dash.app. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Dash.app. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Dash.app by ID. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Search Users](actions/search-users.md) | read | Finds users in Dash.app by search criteria. |

