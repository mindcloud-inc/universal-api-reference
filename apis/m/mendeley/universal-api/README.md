# <img src="https://images.mindcloud.co/apps/icons/id-grk9e-ry-h-1776887248093_1776887265702.png" alt="Mendeley logo" width="28" height="28"> Mendeley: Universal API

Reference manager and academic collaboration platform for managing research libraries, documents, profiles, groups, and annotations through the Mendeley API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mendeley/latest
- **Category:** Content & Files / Storage
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mendeley.com
- **Vendor API docs:** https://dev.mendeley.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get My Profile](actions/get-my-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendeley/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation](actions/create-annotation.md) | create |  |
| [Delete Annotation](actions/delete-annotation.md) | delete |  |
| [List Annotations](actions/list-annotations.md) | read |  |
| [Update Annotation](actions/update-annotation.md) | update |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |
| [Get BibTeX Document](actions/get-bibtex-document.md) | read |  |
| [Get Document](actions/get-document.md) | read |  |
| [List BibTeX Documents](actions/list-bibtex-documents.md) | read |  |
| [List Documents](actions/list-documents-stage3.md) | read |  |
| [List Folder Documents](actions/list-folder-documents.md) | read |  |
| [Update Document](actions/update-document.md) | update |  |

### Document Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Metadata Lookup](actions/metadata-lookup.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Trashed Document](actions/delete-trashed-document.md) | delete |  |
| [Get Catalog Document](actions/get-catalog-document.md) | read |  |
| [Get Trashed Document](actions/get-trashed-document.md) | read |  |
| [List Catalog Documents](actions/list-catalog-documents.md) | read |  |
| [List Trashed Documents](actions/list-trashed-documents.md) | read |  |
| [Restore Document](actions/restore-document.md) | update |  |
| [Trash Document](actions/trash-document.md) | update |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [List Files](actions/list-files.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Add Document To Folder](actions/add-document-to-folder.md) | create |  |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Remove Document From Folder](actions/remove-document-from-folder.md) | delete |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Update My Profile](actions/update-my-profile.md) | update |  |

