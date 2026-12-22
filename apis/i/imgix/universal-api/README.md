# <img src="https://images.mindcloud.co/apps/icons/imgix-icon-square_1776185662136.png" alt="imgix logo" width="28" height="28"> imgix: Universal API

Programmatic access to the imgix Management API for sources, assets, reports, purges, and upload-session workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/imgix/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.imgix.com
- **Vendor API docs:** https://docs.imgix.com/en-US/apis/management/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sources](actions/list-sources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imgix/actions/list-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Add Asset From Origin](actions/add-asset-from-origin.md) | create | Adds an asset from origin to imgix. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from an imgix source. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets from an imgix source. |
| [Overwrite Uploaded Asset](actions/overwrite-uploaded-asset.md) | update | Overwrites an uploaded asset in an imgix source. |
| [Publish Asset](actions/publish-asset.md) | update | Publishes an asset in imgix. |
| [Refresh Asset](actions/refresh-asset.md) | update | Refreshes an asset in imgix from origin. |
| [Unpublish Asset](actions/unpublish-asset.md) | delete | Unpublishes an asset in imgix. |
| [Update Asset](actions/update-asset.md) | update | Updates an asset in imgix. |
| [Upload Asset](actions/upload-asset.md) | create | Uploads an asset to an imgix source. |

### Purge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purge](actions/create-purge.md) | delete | Purges an asset from the imgix cache. |
| [Purge Sub-image](actions/purge-sub-image.md) | delete | Purges a sub-image from the imgix cache. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves a report from imgix. |
| [List Reports](actions/list-reports.md) | read | Retrieves reports from imgix. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a source in imgix. |
| [Get Source](actions/get-source.md) | read | Retrieves a source from imgix. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from imgix. |
| [Update Source](actions/update-source.md) | update | Updates a source in imgix. |

### Upload Session

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Upload Session](actions/cancel-upload-session.md) | delete | Cancels an upload session in imgix. |
| [Close Upload Session](actions/close-upload-session.md) | update |  |
| [Get Upload Session](actions/get-upload-session.md) | read | Retrieves an upload session from imgix. |
| [Open Upload Session](actions/open-upload-session.md) | create | Opens an upload session in imgix. |

