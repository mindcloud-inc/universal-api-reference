# <img src="https://images.mindcloud.co/apps/icons/docupipe-icon-final_1776449436868.png" alt="DocuPanda - Document Understanding logo" width="28" height="28"> DocuPanda - Document Understanding: Universal API

DocuPanda (now DocuPipe) provides document parsing, OCR, schema extraction, standardization, analysis, classification, review, workflow, and webhook APIs for understanding unstructured documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docuPandaDocumentUnderstanding/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 95
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docupipe.ai
- **Vendor API docs:** https://docs.docupipe.ai/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPandaDocumentUnderstanding/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (95)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Class](actions/delete-class.md) | delete | Deletes an existing class from DocuPanda. |
| [List Classes](actions/list-classes.md) | read | Retrieves classes from DocuPanda. |
| [Add a Class](actions/post-add-class.md) | create | Creates a new class in DocuPanda. |
| [Classify Documents](actions/post-classify-batch.md) | create | Creates document classifications in DocuPanda. |
| [Copy a Class to Another Workspace](actions/post-copy-classification.md) | create | Creates a class copy in another DocuPanda workspace. |
| [Expand Class Taxonomy](actions/post-expand-taxonomy.md) | create | Creates class taxonomy expansions in DocuPanda. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Download OCR PDFs](actions/bulk-ocr-download.md) | create | Creates a bulk OCR PDF download URL in DocuPanda. |
| [Bulk Download Original Documents](actions/bulk-original-download.md) | create | Creates a bulk original document download URL in DocuPanda. |
| [Delete a Document](actions/delete-document.md) | delete | Deletes an existing document from DocuPanda. |
| [Delete Multiple Documents](actions/delete-documents.md) | delete | Deletes existing documents from DocuPanda. |
| [Download OCR URL](actions/download-ocr-url.md) | read | Retrieves an OCR PDF download URL from DocuPanda. |
| [Download Original URL](actions/download-original-url.md) | read | Retrieves an original document download URL from DocuPanda. |
| [Download Public URL](actions/download-public-url.md) | read | Retrieves a public document URL from DocuPanda. |
| [Retrieve a Processed Document](actions/get-document.md) | read | Retrieves a processed document from DocuPanda. |
| [Retrieve Detailed Processing Result](actions/get-document-detailed.md) | read | Retrieves detailed processing results from DocuPanda. |
| [Get Document Count](actions/get-document-summary.md) | read | Retrieves document counts from DocuPanda. |
| [Get Schema Proposals](actions/get-proposed-schemas.md) | read | Retrieves schema proposals for a document from DocuPanda. |
| [List Dataset Names](actions/list-datasets.md) | read | Retrieves dataset names from DocuPanda. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from DocuPanda. |
| [Submit a Document for Processing](actions/post-document.md) | create | Creates a document processing request in DocuPanda. |
| [Merge Documents](actions/post-merge.md) | create | Creates a merged document in DocuPanda. |
| [Split a Document](actions/post-split.md) | create | Creates split documents from a DocuPanda document. |
| [Split a Document](actions/post-split-document.md) | create | Creates split documents from a DocuPanda document. |
| [Search Documents](actions/search-documents.md) | read | Finds documents in DocuPanda by filename or document ID. |
| [Update Dataset](actions/update-documents-dataset.md) | update | Updates document datasets in DocuPanda. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Download Standardization Excels](actions/bulk-excel-download.md) | create | Creates a bulk standardization Excel download URL in DocuPanda. |
| [Bulk Download Standardization XMLs](actions/bulk-xml-download.md) | create | Creates a bulk standardization XML download URL in DocuPanda. |
| [Delete Multiple Analyses](actions/delete-analyses.md) | delete | Deletes existing analyses from DocuPanda. |
| [Delete a Standardization](actions/delete-standardization.md) | delete | Deletes an existing standardization from DocuPanda. |
| [Delete Multiple Standardizations](actions/delete-standardizations.md) | delete | Deletes existing standardizations from DocuPanda. |
| [Download Excel URL](actions/download-excel-url.md) | read | Retrieves a standardization Excel download URL from DocuPanda. |
| [Retrieve Analysis](actions/get-analysis.md) | read | Retrieves an analysis from DocuPanda. |
| [Retrieve a Standardization JSON](actions/get-standardization.md) | read | Retrieves a standardization JSON result from DocuPanda. |
| [Get Standardization Count](actions/get-standardization-count.md) | read | Retrieves standardization counts from DocuPanda. |
| [Get Standardization Count](actions/get-standardization-summary.md) | read | Retrieves standardization counts from DocuPanda. |
| [Retrieve a Standardization XML](actions/get-standardization-xml.md) | read | Retrieves a standardization XML result from DocuPanda. |
| [List Analyses](actions/list-analyses.md) | read | Retrieves analyses from DocuPanda. |
| [List Standardizations](actions/list-standardizations.md) | read | Retrieves standardizations from DocuPanda. |
| [Match a standardization to a list of candidates](actions/match-standardization.md) | create | Creates a standardization match in DocuPanda. |
| [Analyze Data](actions/post-analyze-data.md) | create | Creates a batch analysis in DocuPanda. |
| [Analyze Document](actions/post-analyze-document.md) | create | Creates a document analysis in DocuPanda. |
| [Query Standardizations](actions/post-query.md) | create | Creates a natural-language standardization query in DocuPanda. |
| [Standardize Documents](actions/post-standardize-batch.md) | create | Creates standardizations in DocuPanda. |
| [Standardize V2 (Stable)](actions/post-standardize-batch-v2.md) | create | Creates V2 standardizations in DocuPanda. |
| [Standardize V3 (Beta)](actions/post-standardize-v3.md) | create | Creates V3 standardizations in DocuPanda. |
| [Search Standardizations](actions/search-standardizations.md) | read | Finds standardizations in DocuPanda by filename or IDs. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves service health details from DocuPanda. |
| [Health Check Post](actions/health-check-post.md) | create |  |
| [Root](actions/root.md) | read | Retrieves service details from DocuPanda. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Schema](actions/delete-schema.md) | delete | Deletes an existing schema from DocuPanda. |
| [Retrieve a Schema](actions/get-schema.md) | read | Retrieves a schema from DocuPanda. |
| [Retrieve a Schema](actions/get-schema-by-id.md) | read | Retrieves a schema from DocuPanda. |
| [List Schemas](actions/list-schemas.md) | read | Retrieves schemas from DocuPanda. |
| [Copy a Schema to Another Workspace](actions/post-copy-schema.md) | create | Creates a schema copy in another DocuPanda workspace. |
| [Edit a Schema](actions/post-edit-schema.md) | update | Updates an existing schema in DocuPanda. |
| [Expand a Schema](actions/post-expand-schema.md) | update | Updates an existing schema with new documents in DocuPanda. |
| [Refine a Schema](actions/post-refine-schema.md) | update | Updates an existing schema from feedback in DocuPanda. |
| [Add a New Schema](actions/post-schema.md) | create | Creates a new schema in DocuPanda. |
| [AutoGenerate a Schema](actions/post-schema-autogenerate.md) | create | Creates a schema from documents in DocuPanda. |
| [Update a Schema](actions/post-update-schema.md) | update | Updates a schema by creating a new version in DocuPanda. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Reviews](actions/delete-reviews.md) | delete | Deletes existing reviews from DocuPanda. |
| [Generate a Presigned URL for a Review](actions/get-presigned-url.md) | read | Retrieves a presigned review URL from DocuPanda. |
| [Retrieve a Review by ID](actions/get-review-by-id.md) | read | Retrieves a review by ID from DocuPanda. |
| [Retrieve review by standardization ID](actions/get-standardization-review.md) | read | Retrieves a review by standardization ID from DocuPanda. |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from DocuPanda. |
| [Generate a Visual Review](actions/post-review-batch.md) | create | Creates a visual review in DocuPanda. |
| [Update a Review](actions/update-review.md) | update | Updates an existing review in DocuPanda. |

### Webhookendpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Deregister an Endpoint](actions/delete-endpoint.md) | create |  |
| [Register an Endpoint](actions/generate-endpoint.md) | create | Creates a webhook endpoint in DocuPanda. |
| [Get Webhook Portal URL](actions/get-portal-link.md) | read | Retrieves a webhook portal URL from DocuPanda. |
| [Webhook Readme](actions/webhook-readme.md) | create |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Workflow](actions/delete-workflow.md) | delete | Deletes an existing workflow from DocuPanda. |
| [List your Workflows](actions/list-workflows.md) | read | Retrieves workflows from DocuPanda. |
| [Create a Workflow](actions/post-workflow-on-submit-document.md) | create | Creates an on-submit workflow in DocuPanda. |
| [Update a Workflow](actions/update-workflow.md) | update | Updates an existing workflow in DocuPanda. |

### Workflowrun

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Jobs](actions/delete-jobs.md) | delete | Deletes existing jobs from DocuPanda. |
| [Retrieve Classification Job](actions/get-classify-job.md) | read | Retrieves a classification job from DocuPanda. |
| [Retrieve a Job](actions/get-job.md) | read | Retrieves a job from DocuPanda. |
| [Get Job Count](actions/get-job-summary.md) | read | Retrieves job counts from DocuPanda. |
| [Retrieve AutoGenerate Schema Job](actions/get-schema-autogenerate-job.md) | read | Retrieves a schema generation job from DocuPanda. |
| [Retrieve Split Job](actions/get-split-job.md) | read | Retrieves a split job from DocuPanda. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from DocuPanda. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Add Workspace Member](actions/add-workspace-member.md) | create | Creates a workspace member in DocuPanda. |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in DocuPanda. |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes an existing workspace from DocuPanda. |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves workspace account details from DocuPanda. |
| [Get Workspace Billing Info](actions/get-workspace-billing-info.md) | read | Retrieves workspace billing details from DocuPanda. |
| [Leave Workspace](actions/leave-workspace.md) | delete | Deletes your workspace membership from DocuPanda. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from DocuPanda. |
| [Remove Workspace Member](actions/remove-workspace-member.md) | delete | Deletes a workspace member from DocuPanda. |
| [Remove Workspace Member By Email](actions/remove-workspace-member-by-email.md) | delete | Deletes a workspace member by email from DocuPanda. |
| [Update Workspace Apikey](actions/update-workspace-apikey.md) | update | Updates a workspace API key in DocuPanda. |
| [Update Workspace Member](actions/update-workspace-member.md) | update | Updates an existing workspace member in DocuPanda. |
| [Update Workspace Member Role](actions/update-workspace-member-role.md) | update | Updates a workspace member role in DocuPanda. |
| [Update Workspace Name](actions/update-workspace-name.md) | update | Updates an existing workspace name in DocuPanda. |

