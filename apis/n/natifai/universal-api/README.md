# <img src="https://images.mindcloud.co/apps/icons/cropped-favicon-natif_1776100824963.png" alt="Natif.ai logo" width="28" height="28"> Natif.ai: Universal API

Document AI API for uploading documents, extracting OCR and structured data, managing workflows, and checking usage in Natif.ai.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/natifai/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://natif.ai
- **Vendor API docs:** https://developer.natif.ai/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Available Workflows](actions/list-available-workflows.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/natifai/actions/list-available-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Share Token](actions/create-document-share-token.md) | create | Creates a document sharing token in Natif.ai. |
| [List Document Share Tokens](actions/list-document-share-tokens.md) | read | Retrieves document sharing tokens from Natif.ai. |
| [Revoke Document Share Token](actions/revoke-document-share-token.md) | delete | Deletes an existing document sharing token from Natif.ai. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Reseller Customers](actions/list-reseller-customers.md) | read | Retrieves reseller customer records from Natif.ai. |
| [List User Management Customers](actions/list-user-management-customers.md) | read | Retrieves customers from Natif.ai user management. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Natif.ai. |
| [Find Uploaded Documents](actions/find-uploaded-documents.md) | read | Finds uploaded documents in Natif.ai by filter criteria. |
| [Get Document](actions/get-document.md) | read | Retrieves a document and its processing status from Natif.ai. |
| [Get Document PDF](actions/get-document-pdf.md) | read | Retrieves a processed document PDF from Natif.ai. |
| [Get Extraction Results](actions/get-extraction-results.md) | read | Retrieves extraction results for a document from Natif.ai. |
| [Get OCR Results](actions/get-ocr-results.md) | read | Retrieves OCR results for a document from Natif.ai. |
| [Get Processed Page Images](actions/get-processed-page-images.md) | read | Retrieves processed page images for a document from Natif.ai. |
| [Upload Document For Capturing](actions/upload-document-for-capturing.md) | create | Creates a new document for capturing in Natif.ai. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Report Document Extraction Error](actions/report-document-extraction-error.md) | create | Creates an extraction error report for a document in Natif.ai. |
| [Report Extraction Errors](actions/report-extraction-errors.md) | create | Creates an extraction error report for Natif.ai processing. |
| [Send Processing Feedback](actions/send-processing-feedback.md) | create | Creates processing feedback for a document in Natif.ai. |
| [View Daily Workflow Usage](actions/view-daily-workflow-usage.md) | read | Retrieves daily usage details for a Natif.ai workflow. |
| [View Hourly Workflow Usage](actions/view-hourly-workflow-usage.md) | read | Retrieves hourly usage details for a Natif.ai workflow. |
| [View Monthly Workflow Usage](actions/view-monthly-workflow-usage.md) | read | Retrieves monthly usage details for a Natif.ai workflow. |
| [View Weekly Workflow Usage](actions/view-weekly-workflow-usage.md) | read | Retrieves weekly usage details for a Natif.ai workflow. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List User Management Users](actions/list-user-management-users.md) | read | Retrieves users from Natif.ai user management. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow OpenAPI Spec](actions/get-workflow-openapi-spec.md) | read | Retrieves the OpenAPI spec for a Natif.ai workflow. |
| [List Available Workflows](actions/list-available-workflows.md) | read | Retrieves available processing workflows from Natif.ai. |
| [List Reseller Customer Workflows](actions/list-reseller-customer-workflows.md) | read | Retrieves workflows for a reseller customer in Natif.ai. |

