# <img src="https://images.mindcloud.co/apps/icons/craft-my-pdf_1773343667860.png" alt="CraftMyPDF logo" width="28" height="28"> CraftMyPDF: Universal API

Create PDFs and images, manage templates, and edit documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/craftMyPDF/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://craftmypdf.com
- **Vendor API docs:** https://craftmypdf.com/docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get account information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/craftMyPDF/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get account information](actions/get-account-information.md) | read | Retrieves account information from your CraftMyPDF account. |

### Editor Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create editor session](actions/create-editor-session.md) | create | Creates an editor session in CraftMyPDF. |
| [Deactivate editor session](actions/deactivate-editor-session.md) | update | Deactivates an editor session in CraftMyPDF. |

### Image

| Action | Operation | Description |
| --- | --- | --- |
| [Create an image](actions/create-an-image.md) | create | Creates an image file in CraftMyPDF. |

### Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Add text to a PDF](actions/add-text-to-apdf.md) | update | Adds text to a PDF in CraftMyPDF. |
| [Add watermark to a PDF](actions/add-watermark-to-apdf.md) | update | Adds a watermark to a PDF in CraftMyPDF. |
| [Create a PDF](actions/create-apdf.md) | create | Creates a PDF document in CraftMyPDF. |
| [Create a PDF asynchronously](actions/create-apdf-asynchronously.md) | create | Creates a PDF asynchronously in CraftMyPDF. |
| [Create PDFs parallelly](actions/create-pd-fs-parallelly.md) | create | Creates multiple PDFs in parallel in CraftMyPDF. |
| [Create PDF from templates](actions/create-pdf-from-templates.md) | create | Creates a PDF from templates in CraftMyPDF. |
| [Get PDF Information](actions/get-pdf-information.md) | read | Retrieves PDF file information from CraftMyPDF. |
| [Merge PDF URLs](actions/merge-pdfur-ls.md) | create | Merges PDF files from URLs in CraftMyPDF. |
| [Update fillable fields](actions/update-fillable-fields.md) | update | Updates fillable PDF fields in CraftMyPDF. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create a new template](actions/create-a-new-template.md) | create | Creates a new template in CraftMyPDF. |
| [Delete template](actions/delete-template.md) | delete | Deletes a template record from CraftMyPDF. |
| [Get template](actions/get-template.md) | read | Retrieves a template record from CraftMyPDF. |
| [List templates](actions/list-templates.md) | read | Retrieves templates from your CraftMyPDF account. |
| [Transfer a template](actions/transfer-a-template.md) | update | Transfers a template to another CraftMyPDF account. |
| [Update template](actions/update-template.md) | update | Updates an existing template in CraftMyPDF. |

### Template Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Query template usage](actions/query-template-usage.md) | read | Retrieves template usage details from CraftMyPDF. |

### Template Version

| Action | Operation | Description |
| --- | --- | --- |
| [List template versions](actions/list-template-versions.md) | read | Retrieves template versions from your CraftMyPDF account. |
| [Retain template versions](actions/retain-template-versions.md) | update | Updates retained template versions in CraftMyPDF. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List transactions](actions/list-transactions.md) | read | Retrieves transactions from your CraftMyPDF account. |

