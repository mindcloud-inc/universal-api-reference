# <img src="https://images.mindcloud.co/apps/icons/m-obidi_1775060318349.png" alt="MOBIDI logo" width="28" height="28"> MOBIDI: Universal API

Manage mobile teams, forms, reports, and dashboards

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mOBIDI/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mobidi.com/
- **Vendor API docs:** https://destek.dece.com.tr/space/PAR/1308360709/Mobidi+Office+API+Documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Query Record Counts](actions/query-record-counts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/query-record-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Attachment](actions/upload-attachment.md) | create | Uploads an attachment to a MOBIDI record. |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves available dashboards from MOBIDI. |

### Layer

| Action | Operation | Description |
| --- | --- | --- |
| [Save Layer](actions/save-layer.md) | create | Creates or updates a layer in MOBIDI. |

### Login Provider

| Action | Operation | Description |
| --- | --- | --- |
| [List Allowed Login Providers](actions/list-allowed-login-providers.md) | read | Retrieves allowed login providers from MOBIDI. |

### Mobidi Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mobidi Folder Path](actions/get-mobidi-folder-path.md) | read | Retrieves the configured MOBIDI folder path. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image Thumbnail](actions/generate-image-thumbnail.md) | update | Generates an image thumbnail for a MOBIDI attachment. |
| [Get Attachment](actions/get-attachment.md) | read | Retrieves an attachment from a MOBIDI record. |
| [Get New Record Template](actions/get-new-record-template.md) | read | Retrieves a new record template from MOBIDI. |
| [Get Next Or Previous Record](actions/get-next-or-previous-record.md) | read | Retrieves the next or previous record in MOBIDI. |
| [Get Record Change Log](actions/get-record-change-log.md) | read | Retrieves a record change log from MOBIDI. |
| [Get Record Detail](actions/get-record-detail.md) | read | Retrieves detailed record data from MOBIDI. |
| [Rotate Image](actions/rotate-image.md) | update | Rotates an image attachment in MOBIDI. |
| [Update Annotations](actions/update-annotations.md) | update | Updates annotations on a MOBIDI record. |

### Query Counter

| Action | Operation | Description |
| --- | --- | --- |
| [Query Record Counts](actions/query-record-counts.md) | read | Retrieves record counts for a MOBIDI query. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Record](actions/create-or-update-record.md) | create | Creates or updates a record in MOBIDI. |
| [Query Records](actions/query-records.md) | read | Retrieves records from a MOBIDI query. |

### Saved Query

| Action | Operation | Description |
| --- | --- | --- |
| [List Saved Queries](actions/list-saved-queries.md) | read | Retrieves saved user queries from MOBIDI. |
| [Save Query For User](actions/save-query-for-user.md) | create | Saves a query for a MOBIDI user. |
| [Set Default Query](actions/set-default-query.md) | update | Sets the default query in MOBIDI. |
| [Update Or Delete Saved Query](actions/update-or-delete-saved-query.md) | update | Updates or deletes a saved query in MOBIDI. |

### Sync Health

| Action | Operation | Description |
| --- | --- | --- |
| [Check Sync Health](actions/check-sync-health.md) | read | Retrieves sync health details from MOBIDI. |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create Token](actions/create-token.md) | create | Creates an access token in MOBIDI. |
| [Create Token For User](actions/create-token-for-user.md) | create | Creates a user access token in MOBIDI. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [List All Layers](actions/list-all-layers.md) | read | Retrieves all layers from MOBIDI. |

