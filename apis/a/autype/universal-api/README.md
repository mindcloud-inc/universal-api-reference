# <img src="https://images.mindcloud.co/apps/icons/autype_1777387202853.png" alt="Autype logo" width="28" height="28"> Autype: Universal API

Autype Developer API for programmatic document generation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/autype/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://autype.com
- **Vendor API docs:** https://docs.autype.com/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Key Info](actions/get-api-key-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autype/actions/get-api-key-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Key Info](actions/get-api-key-info.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Autype. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Autype. |
| [Get Document Variables](actions/get-document-variables.md) | read | Retrieves document variables from Autype. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Autype. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Document JSON](actions/validate-document-json.md) | read | Validates document JSON content in Autype. |
| [Validate Markdown](actions/validate-markdown.md) | read | Validates document markdown content in Autype. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes an existing tool file from Autype. |
| [Delete Temporary Image](actions/delete-temporary-image.md) | delete | Deletes a temporary image from Autype. |
| [Download File](actions/download-file.md) | read | Downloads a tool file from Autype. |
| [Get File Details](actions/get-file-details.md) | read | Retrieves tool file details from Autype. |
| [List Files](actions/list-files.md) | read | Retrieves tool files from Autype. |
| [List Temporary Images](actions/list-temporary-images.md) | read | Retrieves temporary images from Autype. |
| [Upload File](actions/upload-file.md) | create | Uploads a tool file to Autype. |
| [Upload Temporary Image](actions/upload-temporary-image.md) | create | Uploads a temporary image to Autype. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [List Render Jobs](actions/list-render-jobs.md) | read | Retrieves render jobs from Autype. |
| [Render Document](actions/render-document.md) | create | Creates a temporary document render job from JSON in Autype. |
| [Render Markdown](actions/render-markdown.md) | create | Creates a temporary document render job from markdown in Autype. |
| [Render Persistent Document](actions/render-persistent-document.md) | create | Creates a persistent document render job in Autype. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bulk Render Job From File](actions/create-bulk-render-job-from-file.md) | create | Creates a bulk render job from a file in Autype. |
| [Create Bulk Render Job From JSON](actions/create-bulk-render-job-from-json.md) | create | Creates a bulk render job from JSON in Autype. |
| [Download Bulk Render Output ZIP](actions/download-bulk-render-output-zip.md) | read | Downloads a bulk render output ZIP from Autype. |
| [Download Render Output File](actions/download-render-output-file.md) | read | Downloads a render output file from Autype. |
| [Get Bulk Render Job Status](actions/get-bulk-render-job-status.md) | read | Retrieves bulk render job status from Autype. |
| [Get Render Job Status](actions/get-render-job-status.md) | read | Retrieves render job status from Autype. |
| [Merge PDFs](actions/merge-pdfs.md) | create | Creates a PDF merge job in Autype. |
| [Rotate PDF Pages](actions/rotate-pdf-pages.md) | create | Creates a PDF rotation job in Autype. |
| [Split PDF](actions/split-pdf.md) | create | Creates a PDF split job in Autype. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Autype. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Autype. |

