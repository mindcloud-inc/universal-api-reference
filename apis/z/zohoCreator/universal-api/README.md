# <img src="https://images.mindcloud.co/apps/icons/zoho-creator-header_1775222648150.png" alt="Zoho Creator logo" width="28" height="28"> Zoho Creator: Universal API

Create apps and manage forms, data, and workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoCreator/latest
- **Category:** IT Operations / Database
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/creator/
- **Vendor API docs:** https://www.zoho.com/creator/help/api/v2.1/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Applications](actions/get-applications.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCreator/actions/get-applications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Applications](actions/get-applications.md) | read | Retrieves accessible applications from Zoho Creator. |
| [Get Applications by Workspace](actions/get-applications-by-workspace.md) | read | Retrieves workspace applications from Zoho Creator. |

### Bulk Read Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Read Job](actions/create-bulk-read-job.md) | create | Creates a bulk read job in Zoho Creator. |
| [Get Bulk Read Job Status](actions/get-bulk-read-job-status.md) | read | Retrieves the status of a Zoho Creator bulk read job. |

### Bulk Read Result

| Action | Operation | Description |
| --- | --- | --- |
| [Download Bulk Read Result](actions/download-bulk-read-result.md) | read | Downloads the result of a Zoho Creator bulk read job. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fields](actions/get-fields.md) | read | Retrieves fields from a Zoho Creator form. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Retrieves a file from a Zoho Creator record. |
| [Download File from Subform](actions/download-file-from-subform.md) | read | Retrieves a file from a Zoho Creator subform record. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to a Zoho Creator record. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forms](actions/get-forms.md) | read | Retrieves forms from a Zoho Creator application. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pages](actions/get-pages.md) | read | Retrieves pages from a Zoho Creator application. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Add Records](actions/add-records.md) | create | Creates new records in a Zoho Creator form. |
| [Delete Record by ID](actions/delete-record-by-id.md) | delete | Deletes a specific Zoho Creator record by ID. |
| [Delete Records](actions/delete-records.md) | delete | Deletes records from a Zoho Creator report. |
| [Get Record by ID](actions/get-record-by-id.md) | read | Retrieves a specific Zoho Creator record by ID. |
| [Get Records](actions/get-records.md) | read | Retrieves records from a Zoho Creator report. |
| [Publish Add Records](actions/publish-add-records.md) | create | Creates new records through a Zoho Creator publish form. |
| [Publish Get Record by ID](actions/publish-get-record-by-id.md) | read | Retrieves a specific published Zoho Creator record by ID. |
| [Publish Get Records](actions/publish-get-records.md) | read | Retrieves published records from a Zoho Creator report. |
| [Update Record by ID](actions/update-record-by-id.md) | update | Updates a specific Zoho Creator record by ID. |
| [Update Records](actions/update-records.md) | update | Updates records in a Zoho Creator report. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Reports](actions/get-reports.md) | read | Retrieves reports from a Zoho Creator application. |

### Section

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sections](actions/get-sections.md) | read | Retrieves sections from a Zoho Creator application. |

