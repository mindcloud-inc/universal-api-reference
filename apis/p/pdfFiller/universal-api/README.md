# <img src="https://images.mindcloud.co/apps/icons/pdf-filler_1773855861893.png" alt="PdfFiller logo" width="28" height="28"> PdfFiller: Universal API

Manage PDF templates, fill requests, signatures, and document workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pdfFiller/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pdffiller.com
- **Vendor API docs:** https://pdffiller.readme.io/docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from PdfFiller. |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Filled Form](actions/delete-filled-form.md) | delete | Deletes an existing filled form from PdfFiller. |
| [Download Filled PDF Form](actions/download-filled-pdf-form.md) | read | Downloads a filled PDF form from PdfFiller. |
| [Export Filled Form Data](actions/export-filled-form-data.md) | read | Retrieves exported data for a filled form in PdfFiller. |
| [Get Filled Form](actions/get-filled-form.md) | read | Retrieves a filled form from PdfFiller. |
| [List Filled Forms](actions/list-filled-forms.md) | read | Retrieves filled forms from a PdfFiller fill request. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fillable Form](actions/create-fillable-form.md) | create | Creates a fillable form in PdfFiller. |
| [Create Fillable Form From Completed Document](actions/create-fillable-form-from-completed-document.md) | create | Creates a fillable form in PdfFiller from a completed document. |
| [Create Fillable Form From Downloaded Document](actions/create-fillable-form-from-downloaded-document.md) | create | Creates a fillable form in PdfFiller from a downloaded document. |
| [Delete Fillable Form](actions/delete-fillable-form.md) | delete | Deletes an existing fillable form from PdfFiller. |
| [Download All Filled Forms](actions/download-all-filled-forms.md) | read | Downloads all filled forms from a PdfFiller fill request. |
| [Get Fillable Form](actions/get-fillable-form.md) | read | Retrieves a fillable form from PdfFiller. |
| [List Fillable Forms](actions/list-fillable-forms.md) | read | Retrieves fillable forms from PdfFiller. |
| [Update Fillable Form](actions/update-fillable-form.md) | update | Updates an existing fillable form in PdfFiller. |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signature Request](actions/create-signature-request.md) | create | Creates a signature request in PdfFiller. |
| [Create Signature Request From Completed Document](actions/create-signature-request-from-completed-document.md) | create | Creates a signature request in PdfFiller from a completed document. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template Constructor Link](actions/create-template-constructor-link.md) | create | Creates a constructor link for a PdfFiller template. |
| [Create Template From Upload](actions/create-template-from-upload.md) | create | Creates a template in PdfFiller from an uploaded file. |
| [Create Template From Url](actions/create-template-from-url.md) | create | Creates a template in PdfFiller from a file URL. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from PdfFiller. |
| [Download Template](actions/download-template.md) | read | Downloads a template from PdfFiller. |
| [Download Template Original Document](actions/download-template-original-document.md) | read | Downloads the original document for a PdfFiller template. |
| [Fill Template](actions/fill-template.md) | create | Creates a filled document from a PdfFiller template. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from PdfFiller. |
| [List Template Child Documents](actions/list-template-child-documents.md) | read | Retrieves filled documents for a PdfFiller template. |
| [List Template Fields](actions/list-template-fields.md) | read | Retrieves fields for a PdfFiller template. |
| [List Template Previews](actions/list-template-previews.md) | read | Retrieves previews for a PdfFiller template. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from PdfFiller. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in PdfFiller. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from PdfFiller. |

