# <img src="https://images.mindcloud.co/apps/icons/contentful_1773946469831.png" alt="Contentful logo" width="28" height="28"> Contentful: Universal API

Manage content, entries, assets, and environments in Contentful

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/contentful/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.contentful.com/
- **Vendor API docs:** https://www.contentful.com/developers/docs/references/content-management-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List spaces](actions/list-spaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentful/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Archive asset](actions/archive-asset.md) | update |  |
| [Create asset](actions/create-asset.md) | create |  |
| [Create or update asset](actions/create-or-update-asset.md) | update |  |
| [Delete asset](actions/delete-asset.md) | delete |  |
| [Get asset](actions/get-asset.md) | read |  |
| [List assets](actions/list-assets.md) | read |  |
| [Process asset](actions/process-asset.md) | update |  |
| [Publish asset](actions/publish-asset.md) | update |  |
| [Unarchive asset](actions/unarchive-asset.md) | update |  |
| [Unpublish asset](actions/unpublish-asset.md) | update |  |

### Content Type

| Action | Operation | Description |
| --- | --- | --- |
| [Activate content type](actions/activate-content-type.md) | update |  |
| [Create content type](actions/create-content-type.md) | create |  |
| [Create content type with ID](actions/create-content-type-with-id.md) | create |  |
| [Deactivate content type](actions/deactivate-content-type.md) | update |  |
| [Delete content type](actions/delete-content-type.md) | delete |  |
| [Get content type](actions/get-content-type.md) | read |  |
| [List content types](actions/list-content-types.md) | read |  |

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Archive entry](actions/archive-entry.md) | update |  |
| [Create entry](actions/create-entry.md) | create |  |
| [Create entry with ID](actions/create-entry-with-id.md) | create |  |
| [Delete entry](actions/delete-entry.md) | delete |  |
| [Get entry](actions/get-entry.md) | read |  |
| [List entries](actions/list-entries.md) | read |  |
| [Patch entry](actions/patch-entry.md) | update |  |
| [Publish entry](actions/publish-entry.md) | update |  |
| [Unarchive entry](actions/unarchive-entry.md) | update |  |
| [Unpublish entry](actions/unpublish-entry.md) | update |  |
| [Update entry](actions/update-entry.md) | update |  |

### Entry Reference

| Action | Operation | Description |
| --- | --- | --- |
| [Get entry references](actions/get-entry-references.md) | read |  |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get environment](actions/get-environment.md) | read |  |
| [List environments](actions/list-environments.md) | read |  |

### Environment Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Get environment alias](actions/get-environment-alias.md) | read |  |
| [List environment aliases](actions/list-environment-aliases.md) | read |  |

### Locale

| Action | Operation | Description |
| --- | --- | --- |
| [Create locale](actions/create-locale.md) | create |  |
| [Delete locale](actions/delete-locale.md) | delete |  |
| [Get locale](actions/get-locale.md) | read |  |
| [List locales](actions/list-locales.md) | read |  |
| [Update locale](actions/update-locale.md) | update |  |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Get space](actions/get-space.md) | read |  |
| [List spaces](actions/list-spaces.md) | read |  |

