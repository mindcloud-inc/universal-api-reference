# <img src="https://images.mindcloud.co/apps/icons/docu-pipe_1775676934015.png" alt="DocuPipe logo" width="28" height="28"> DocuPipe: Universal API

Upload documents, extract data, standardize results, and automate workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docuPipe/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 71
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.docupipe.ai
- **Vendor API docs:** https://docs.docupipe.ai/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (71)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves account information from DocuPipe. |

### Analysi

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Data](actions/analyze-data.md) | create | Analyzes structured data in DocuPipe. |
| [Delete Multiple Analyses](actions/delete-multiple-analyses.md) | delete | Deletes multiple analyses from DocuPipe. |
| [List Analyses](actions/list-analyses.md) | read | Retrieves analyses from DocuPipe. |
| [Retrieve Analysis](actions/retrieve-analysis.md) | read | Retrieves an analysis from DocuPipe. |

### Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Add a Class](actions/add-a-class.md) | create | Creates a class in DocuPipe. |
| [Copy a Class to Another Workspace](actions/copy-a-class-to-another-workspace.md) | create | Copies a class to another DocuPipe workspace. |
| [Delete a Class](actions/delete-a-class.md) | delete | Deletes a class from DocuPipe. |
| [List Classes](actions/list-classes.md) | read | Retrieves classes from DocuPipe. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Analyze Document](actions/analyze-document.md) | create | Analyzes a document in DocuPipe. |
| [Bulk Download OCR PDFs](actions/bulk-download-ocrpd-fs.md) | create | Creates bulk OCR PDF download URLs in DocuPipe. |
| [Bulk Download Original Documents](actions/bulk-download-original-documents.md) | create | Creates bulk original document download URLs in DocuPipe. |
| [Classify Documents](actions/classify-documents.md) | create | Classifies documents in DocuPipe. |
| [Delete a Document](actions/delete-a-document.md) | delete | Deletes a document from DocuPipe. |
| [Delete Multiple Documents](actions/delete-multiple-documents.md) | delete | Deletes multiple documents from DocuPipe. |
| [Download OCR URL](actions/download-ocrurl.md) | read | Retrieves an OCR PDF download URL from DocuPipe. |
| [Download Original URL](actions/download-original-url.md) | read | Retrieves an original document download URL from DocuPipe. |
| [Download Public URL](actions/download-public-url.md) | read | Retrieves a public document download URL from DocuPipe. |
| [Get Document Count](actions/get-document-count.md) | read | Retrieves the document count from DocuPipe. |
| [Get Schema Proposals](actions/get-schema-proposals.md) | read | Retrieves schema proposals for a DocuPipe document. |
| [List Dataset Names](actions/list-dataset-names.md) | read | Retrieves dataset names from DocuPipe. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from DocuPipe. |
| [Merge Documents](actions/merge-documents.md) | create | Merges documents in DocuPipe. |
| [Retrieve a Processed Document](actions/retrieve-a-processed-document.md) | read | Retrieves a processed document from DocuPipe. |
| [Retrieve Detailed Processing Result](actions/retrieve-detailed-processing-result.md) | read | Retrieves detailed processing results from DocuPipe. |
| [Search Documents](actions/search-documents.md) | read | Finds documents in DocuPipe. |
| [Split a Document](actions/split-a-document.md) | create | Splits a document in DocuPipe. |
| [Submit a Document for Processing](actions/submit-a-document-for-processing.md) | create | Submits a document for processing in DocuPipe. |
| [Update Dataset](actions/update-dataset.md) | update | Updates a dataset for DocuPipe documents. |

### Health Check

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves DocuPipe health status. |

### Health Check Post

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check Post](actions/health-check-post.md) | create | Performs a POST health check in DocuPipe. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Jobs](actions/delete-jobs.md) | delete | Deletes jobs from DocuPipe. |
| [Get Job Count](actions/get-job-count.md) | read | Retrieves the job count from DocuPipe. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves jobs from DocuPipe. |
| [Retrieve a Job](actions/retrieve-a-job.md) | read | Retrieves a job from DocuPipe. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Reviews](actions/delete-reviews.md) | delete | Deletes reviews from DocuPipe. |
| [Generate a Presigned URL for a Review](actions/generate-a-presigned-url-for-a-review.md) | read | Retrieves a presigned review URL from DocuPipe. |
| [Generate a Visual Review](actions/generate-a-visual-review.md) | create | Creates a visual review in DocuPipe. |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from DocuPipe. |
| [Retrieve a Review by ID](actions/retrieve-a-review-by-id.md) | read | Retrieves a review from DocuPipe by ID. |
| [Retrieve review by standardization ID](actions/retrieve-review-by-standardization-id.md) | read | Retrieves a review by standardization ID in DocuPipe. |
| [Update a Review](actions/update-a-review.md) | update | Updates a review in DocuPipe. |

### Root

| Action | Operation | Description |
| --- | --- | --- |
| [Root](actions/root.md) | read | Retrieves the DocuPipe API root response. |

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Add a New Schema](actions/add-a-new-schema.md) | create | Creates a schema in DocuPipe. |
| [AutoGenerate a Schema](actions/auto-generate-a-schema.md) | create | Generates a schema in DocuPipe. |
| [Copy a Schema to Another Workspace](actions/copy-a-schema-to-another-workspace.md) | create | Copies a schema to another DocuPipe workspace. |
| [Delete a Schema](actions/delete-a-schema.md) | delete | Deletes a schema from DocuPipe. |
| [Edit a Schema](actions/edit-a-schema.md) | update | Updates a schema in DocuPipe. |
| [List Schemas](actions/list-schemas.md) | read | Retrieves schemas from DocuPipe. |
| [Retrieve a Schema](actions/retrieve-a-schema.md) | read | Retrieves a schema from DocuPipe. |

### Standardization

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Download Standardization Excels](actions/bulk-download-standardization-excels.md) | create | Creates bulk Excel download URLs for DocuPipe standardizations. |
| [Bulk Download Standardization XMLs](actions/bulk-download-standardization-xm-ls.md) | create | Creates bulk XML download URLs for DocuPipe standardizations. |
| [Delete a Standardization](actions/delete-a-standardization.md) | delete | Deletes a standardization from DocuPipe. |
| [Delete Multiple Standardizations](actions/delete-multiple-standardizations.md) | delete | Deletes multiple standardizations from DocuPipe. |
| [Download Excel URL](actions/download-excel-url.md) | read | Retrieves an Excel download URL from DocuPipe. |
| [Get Standardization Count](actions/get-standardization-count.md) | read | Retrieves the standardization count from DocuPipe. |
| [List Standardizations](actions/list-standardizations.md) | read | Retrieves standardizations from DocuPipe. |
| [Match a standardization to a list of candidates](actions/match-a-standardization-to-a-list-of-candidates.md) | create | Matches a standardization to candidates in DocuPipe. |
| [Query Standardizations](actions/query-standardizations.md) | create | Queries standardizations in DocuPipe. |
| [Retrieve a Standardization JSON](actions/retrieve-a-standardization-json.md) | read | Retrieves standardization JSON from DocuPipe. |
| [Retrieve a Standardization XML](actions/retrieve-a-standardization-xml.md) | read | Retrieves standardization XML from DocuPipe. |
| [Search Standardizations](actions/search-standardizations.md) | read | Finds standardizations in DocuPipe. |
| [Standardize V2 (Stable)](actions/standardize-v2-stable.md) | create | Standardizes documents in DocuPipe using V2. |
| [Standardize V3 (Beta)](actions/standardize-v3-beta.md) | create | Standardizes documents in DocuPipe using V3. |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Deregister an Endpoint](actions/deregister-an-endpoint.md) | delete | Deletes a webhook endpoint from DocuPipe. |
| [Get Webhook Portal URL](actions/get-webhook-portal-url.md) | read | Retrieves the webhook portal URL from DocuPipe. |
| [Register an Endpoint](actions/register-an-endpoint.md) | create | Registers a webhook endpoint in DocuPipe. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create a Workflow](actions/create-a-workflow.md) | create | Creates a workflow in DocuPipe. |
| [Delete a Workflow](actions/delete-a-workflow.md) | delete | Deletes a workflow from DocuPipe. |
| [List your Workflows](actions/list-your-workflows.md) | read | Retrieves workflows from DocuPipe. |
| [Update a Workflow](actions/update-a-workflow.md) | update | Updates a workflow in DocuPipe. |

