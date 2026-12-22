# <img src="https://images.mindcloud.co/apps/icons/icon-1_1781722611690.png" alt="Document AI logo" width="28" height="28"> Document AI: Universal API

Document AI: Extract text, fields, tables, and summaries

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/documentAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloudmersive.com/document-ai-api
- **Vendor API docs:** https://api.cloudmersive.com/docs/documentai.asp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Answer Document Questions](actions/answer-document-questions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/answer-document-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "InputFile": "string"
  }
}'
```

## Actions (18)

### Advanced Document Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Classify Document Advanced](actions/classify-document-advanced.md) | read | Classifies a document using advanced Document AI. |

### Advanced Document Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Document Advanced](actions/summarize-document-advanced.md) | read |  |

### Advanced Extracted Document Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Document Field Values Advanced](actions/extract-document-field-values-advanced.md) | read | Extracts field values from a document using advanced Document AI. |

### Document Batch Job Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Batch Job Status](actions/get-document-batch-job-status.md) | read | Retrieves the status and result of a Document AI batch job. |

### Document Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Classify Document](actions/classify-document.md) | read | Classifies a document using Document AI. |

### Document Classification Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Start Document Classification Batch Job](actions/start-document-classification-batch-job.md) | create | Creates a document classification batch job in Document AI. |

### Document Extraction Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Start Document Fields and Tables Batch Job](actions/start-document-fields-and-tables-batch-job.md) | create | Creates a document extraction batch job in Document AI. |

### Document Field Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Start Document Field Values Batch Job](actions/start-document-field-values-batch-job.md) | create | Creates a document field extraction batch job in Document AI. |

### Document Policy Result

| Action | Operation | Description |
| --- | --- | --- |
| [Enforce Document Policies](actions/enforce-document-policies.md) | read | Evaluates a document against policies in Document AI. |

### Document Question Answers

| Action | Operation | Description |
| --- | --- | --- |
| [Answer Document Questions](actions/answer-document-questions.md) | read |  |

### Document Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Summarize Document](actions/summarize-document.md) | read | Generates a one-paragraph summary of a document using Document AI. |

### Document Text Batch Job

| Action | Operation | Description |
| --- | --- | --- |
| [Start Document Text Batch Job](actions/start-document-text-batch-job.md) | create | Creates a document text extraction batch job in Document AI. |

### Extracted Document Barcodes

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Document Barcodes](actions/extract-document-barcodes.md) | read | Extracts barcodes from a document using Document AI. |

### Extracted Document Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Document Field Values](actions/extract-document-field-values.md) | read | Extracts field values from a document using Document AI. |

### Extracted Document Fields And Tables

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Document Fields and Tables](actions/extract-document-fields-and-tables.md) | read | Extracts fields and tables from a document using Document AI. |

### Extracted Document Tables

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Document Tables](actions/extract-document-tables.md) | read | Extracts tables from a document using Document AI. |

### Extracted Document Text

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Document Text](actions/extract-document-text.md) | read | Extracts text from a document using Document AI. |

### Split Document Result

| Action | Operation | Description |
| --- | --- | --- |
| [Split Document](actions/split-document.md) | read |  |

