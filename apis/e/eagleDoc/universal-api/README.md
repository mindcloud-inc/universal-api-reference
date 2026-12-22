# <img src="https://images.mindcloud.co/apps/icons/eagle-doc_1774466389307.png" alt="Eagle Doc logo" width="28" height="28"> Eagle Doc: Universal API

Process receipts, invoices, and documents with Eagle Doc OCR

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eagleDoc/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.eagle-doc.com/en/
- **Vendor API docs:** https://www.eagle-doc.com/en/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Month Usage](actions/get-current-month-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eagleDoc/actions/get-current-month-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Bank Statement Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Bank Statement](actions/parse-bank-statement.md) | create | Creates a bank statement extraction in Eagle Doc. |

### Batch Ocr Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Any Document Batch OCR Task](actions/create-any-document-batch-ocr-task.md) | create | Creates an any-document batch OCR task in Eagle Doc. |
| [Create Finance Document Batch OCR Task](actions/create-finance-document-batch-ocr-task.md) | create | Creates a finance document batch OCR task in Eagle Doc. |
| [Delete Batch OCR Task](actions/delete-batch-ocr-task.md) | delete | Deletes an existing batch OCR task from Eagle Doc. |
| [Get Batch OCR Task](actions/get-batch-ocr-task.md) | read | Retrieves a batch OCR task from Eagle Doc. |

### Business Card Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Business Card](actions/parse-business-card.md) | create | Creates a business card extraction in Eagle Doc. |

### Delivery Sheet Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Delivery Sheet](actions/parse-delivery-sheet.md) | create | Creates a delivery sheet extraction in Eagle Doc. |

### Document Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Process Any Document](actions/process-any-document.md) | create | Creates an any-document extraction in Eagle Doc. |

### Document Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Split Document](actions/split-document.md) | create | Creates document split segments in Eagle Doc. |

### Driving License Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Driving License](actions/parse-driving-license.md) | create | Creates a driving license extraction in Eagle Doc. |

### Employee Id Card Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Employee ID Card](actions/parse-employee-id-card.md) | create | Creates an employee ID card extraction in Eagle Doc. |

### Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Corrected Extraction Feedback](actions/submit-corrected-extraction-feedback.md) | create | Creates corrected extraction feedback in Eagle Doc. |
| [Submit Instruction-Based Feedback](actions/submit-instruction-based-feedback.md) | create | Creates instruction-based feedback in Eagle Doc. |

### Finance Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Process Finance Document](actions/process-finance-document.md) | create | Creates a finance document extraction in Eagle Doc. |

### Invoice Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Process Invoice](actions/process-invoice.md) | create | Creates an invoice extraction in Eagle Doc. |

### Passport Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Passport](actions/parse-passport.md) | create | Creates a passport extraction in Eagle Doc. |

### Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quota Summary](actions/get-quota-summary.md) | read | Retrieves quota summary from Eagle Doc. |

### Receipt Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Process Receipt](actions/process-receipt.md) | create | Creates a receipt extraction in Eagle Doc. |

### Request Log

| Action | Operation | Description |
| --- | --- | --- |
| [List Request Logs](actions/list-request-logs.md) | read | Retrieves API request logs from Eagle Doc. |

### Resume Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Resume](actions/parse-resume.md) | create | Creates a resume extraction in Eagle Doc. |

### Signature

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Signatures](actions/extract-signatures.md) | create | Creates a signature extraction in Eagle Doc. |

### Travel Ticket Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Travel Ticket](actions/parse-travel-ticket.md) | create | Creates a travel ticket extraction in Eagle Doc. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Month Usage](actions/get-current-month-usage.md) | read | Retrieves current month usage from Eagle Doc. |

### Usage Record

| Action | Operation | Description |
| --- | --- | --- |
| [Get Monthly Usage History](actions/get-monthly-usage-history.md) | read | Retrieves monthly usage history from Eagle Doc. |

