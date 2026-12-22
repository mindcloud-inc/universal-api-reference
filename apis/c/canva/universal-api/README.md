# <img src="https://images.mindcloud.co/apps/icons/canva_1773260965573.png" alt="Canva logo" width="28" height="28"> Canva: Universal API

Create, manage, and share Canva designs, folders, and assets

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/canva/latest
- **Category:** Marketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.canva.com
- **Vendor API docs:** https://www.canva.dev/docs/connect/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canva/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Asset

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset](actions/get-asset.md) | read | Retrieves details for a Canva asset. |

### Capability

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Capabilities](actions/get-user-capabilities.md) | read | Retrieves the current Canva user's capabilities. |

### Design

| Action | Operation | Description |
| --- | --- | --- |
| [Create Design](actions/create-design.md) | create | Creates a new design in Canva. |
| [Get Design](actions/get-design.md) | read | Retrieves details for a Canva design. |
| [List Designs](actions/list-designs.md) | read | Retrieves designs from the current Canva user's projects. |

### Design Export Format

| Action | Operation | Description |
| --- | --- | --- |
| [Get Design Export Formats](actions/get-design-export-formats.md) | read | Retrieves export formats for a Canva design. |

### Design Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Design Pages](actions/get-design-pages.md) | read | Retrieves pages for a Canva design. |

### Export Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Design Export Job](actions/create-design-export-job.md) | create | Creates a design export job in Canva. |
| [Get Design Export Job](actions/get-design-export-job.md) | read | Retrieves a Canva design export job. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Canva. |
| [Get Folder](actions/get-folder.md) | read | Retrieves details for a Canva folder. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Canva. |

### Folder Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder Items](actions/list-folder-items.md) | read | Retrieves items in a Canva folder. |
| [Move Folder Item](actions/move-folder-item.md) | update | Moves an item to another Canva folder. |

### Url Asset Upload Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create URL Asset Upload Job](actions/create-url-asset-upload-job.md) | create | Creates a URL asset upload job in Canva. |
| [Get URL Asset Upload Job](actions/get-url-asset-upload-job.md) | read | Retrieves a Canva URL asset upload job. |

### Url Import Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create URL Import Job](actions/create-url-import-job.md) | create | Creates a Canva URL import job. |
| [Get URL Import Job](actions/get-url-import-job.md) | read | Retrieves a Canva URL import job. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves details for the current Canva user. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read | Retrieves the current Canva user's profile. |

