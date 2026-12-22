# <img src="https://images.mindcloud.co/apps/icons/veryfi-icon-square_1776110307623.png" alt="Veryfi OCR logo" width="28" height="28"> Veryfi OCR: Universal API

Veryfi OCR provides OCR and data extraction APIs for receipts, invoices, checks, business cards, contracts, bank statements, tax forms, generic documents, classification, webhooks, and document-to-markdown workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/veryfiOCR/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 76
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.veryfi.com/
- **Vendor API docs:** https://docs.veryfi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Documents](actions/search-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veryfiOCR/actions/search-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (76)

### Contracts

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contract](actions/delete-contract.md) | delete | Deletes a contract from Veryfi OCR. |
| [Get Contract](actions/get-contract.md) | read | Retrieves a contract from Veryfi OCR. |
| [Get Contracts](actions/get-contracts.md) | read | Retrieves contracts from Veryfi OCR. |
| [Process Contract](actions/process-contract.md) | create | Processes a contract in Veryfi OCR. |
| [Update Contract](actions/update-contract.md) | update | Updates a contract in Veryfi OCR. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tag To Document](actions/add-tag-to-document.md) | update | Adds a tag to a document in Veryfi OCR. |
| [Add Tags To Document](actions/add-tags-to-document.md) | create | Adds tags to a document in Veryfi OCR. |
| [Add Webhook](actions/add-webhook.md) | create | Creates a webhook in Veryfi OCR. |
| [Bulk Process Documents](actions/bulk-process-documents.md) | create | Processes multiple documents in Veryfi OCR. |
| [Classify Document](actions/classify-document.md) | create | Classifies a document in Veryfi OCR. |
| [Confirm Webhook](actions/confirm-webhook.md) | create | Confirms a webhook in Veryfi OCR. |
| [Convert Document To Markdown](actions/convert-document-to-markdown.md) | create | Converts a document to markdown in Veryfi OCR. |
| [Create Document Line Item](actions/create-document-line-item.md) | create | Creates a document line item in Veryfi OCR. |
| [Delete All Document Line Items](actions/delete-all-document-line-items.md) | delete | Deletes all document line items from Veryfi OCR. |
| [Delete AnyDoc](actions/delete-any-doc.md) | delete | Deletes an AnyDoc from Veryfi OCR. |
| [Delete Bank Statement](actions/delete-bank-statement.md) | delete | Deletes a bank statement from Veryfi OCR. |
| [Delete Business Card](actions/delete-business-card.md) | delete | Deletes a business card from Veryfi OCR. |
| [Delete Check](actions/delete-check.md) | delete | Deletes a check from Veryfi OCR. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Veryfi OCR. |
| [Delete Document Line Item](actions/delete-document-line-item.md) | delete | Deletes a document line item from Veryfi OCR. |
| [Delete Markdown Document](actions/delete-markdown-document.md) | delete | Deletes a markdown document from Veryfi OCR. |
| [Delete W-2](actions/delete-w2.md) | delete | Deletes a W-2 from Veryfi OCR. |
| [Delete W-8BEN-E](actions/delete-w8ben-e.md) | delete | Deletes a W-8BEN-E from Veryfi OCR. |
| [Delete W-9](actions/delete-w9.md) | delete | Deletes a W-9 from Veryfi OCR. |
| [Get AnyDoc](actions/get-any-doc.md) | read | Retrieves an AnyDoc from Veryfi OCR. |
| [Get AnyDocs](actions/get-any-docs.md) | read | Retrieves AnyDocs from Veryfi OCR. |
| [Get Bank Statement](actions/get-bank-statement.md) | read | Retrieves a bank statement from Veryfi OCR. |
| [Get Bank Statements](actions/get-bank-statements.md) | read | Retrieves bank statements from Veryfi OCR. |
| [Get Business Card](actions/get-business-card.md) | read | Retrieves a business card from Veryfi OCR. |
| [Get Business Cards](actions/get-business-cards.md) | read | Retrieves business cards from Veryfi OCR. |
| [Get Check](actions/get-check.md) | read | Retrieves a check from Veryfi OCR. |
| [Get Checks](actions/get-checks.md) | read | Retrieves checks from Veryfi OCR. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Veryfi OCR. |
| [Get Document Line Item](actions/get-document-line-item.md) | read | Retrieves a document line item from Veryfi OCR. |
| [Get Document Line Items](actions/get-document-line-items.md) | read | Retrieves document line items from Veryfi OCR. |
| [Get Document Tags](actions/get-document-tags.md) | read | Retrieves document tags from Veryfi OCR. |
| [Get Markdown Document](actions/get-markdown-document.md) | read | Retrieves a markdown document from Veryfi OCR. |
| [Get Markdown Documents](actions/get-markdown-documents.md) | read | Retrieves markdown documents from Veryfi OCR. |
| [Get OpenAPI Schema](actions/get-open-api-schema.md) | read | Retrieves the OpenAPI schema from Veryfi OCR. |
| [Get W-2](actions/get-w2.md) | read | Retrieves a W-2 from Veryfi OCR. |
| [Get W-2s](actions/get-w2s.md) | read | Retrieves W-2s from Veryfi OCR. |
| [Get W-8BEN-E](actions/get-w8ben-e.md) | read | Retrieves a W-8BEN-E from Veryfi OCR. |
| [Get W-8BEN-Es](actions/get-w8ben-es.md) | read | Retrieves W-8BEN-Es from Veryfi OCR. |
| [Get W-9](actions/get-w9.md) | read | Retrieves a W-9 from Veryfi OCR. |
| [Get W-9s](actions/get-w9s.md) | read | Retrieves W-9s from Veryfi OCR. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Veryfi OCR. |
| [Process AnyDoc](actions/process-any-doc.md) | create | Processes an AnyDoc in Veryfi OCR. |
| [Process AnyDoc Asynchronously](actions/process-any-doc-async.md) | create | Processes an AnyDoc asynchronously in Veryfi OCR. |
| [Process Bank Statement](actions/process-bank-statement.md) | create | Processes a bank statement in Veryfi OCR. |
| [Process Bank Statement Asynchronously](actions/process-bank-statement-async.md) | create | Processes a bank statement asynchronously in Veryfi OCR. |
| [Process Business Card](actions/process-business-card.md) | create | Processes a business card in Veryfi OCR. |
| [Process Check](actions/process-check.md) | create | Processes a check in Veryfi OCR. |
| [Process Check Asynchronously](actions/process-check-async.md) | create | Processes a check asynchronously in Veryfi OCR. |
| [Process Check With Remittance](actions/process-check-with-remittance.md) | create | Processes a check with remittance in Veryfi OCR. |
| [Process Document](actions/process-document.md) | create | Processes a document in Veryfi OCR. |
| [Process Markdown Document Asynchronously](actions/process-markdown-document-async.md) | create | Processes a markdown document asynchronously in Veryfi OCR. |
| [Process Markdown Document Set](actions/process-markdown-document-set.md) | create | Processes a markdown document set in Veryfi OCR. |
| [Process W-2](actions/process-w2.md) | create | Processes a W-2 in Veryfi OCR. |
| [Process W-8BEN-E](actions/process-w8ben-e.md) | create | Processes a W-8BEN-E in Veryfi OCR. |
| [Process W-9](actions/process-w9.md) | create | Processes a W-9 in Veryfi OCR. |
| [Search Documents](actions/search-documents.md) | read | Finds documents in Veryfi OCR. |
| [Split And Process Bank Statements](actions/split-and-process-bank-statements.md) | create | Processes split bank statements in Veryfi OCR. |
| [Split And Process PDF](actions/split-and-process-pdf.md) | create | Processes documents from a split PDF in Veryfi OCR. |
| [Split And Process W-2 PDF](actions/split-and-process-w2-pdf.md) | create | Processes W-2s from a split PDF in Veryfi OCR. |
| [Unlink All Tags From Document](actions/unlink-all-tags-from-document.md) | delete | Unlinks all tags from a document in Veryfi OCR. |
| [Unlink Tag From Document](actions/unlink-tag-from-document.md) | delete | Unlinks a tag from a document in Veryfi OCR. |
| [Update AnyDoc](actions/update-any-doc.md) | update | Updates an AnyDoc in Veryfi OCR. |
| [Update Bank Statement](actions/update-bank-statement.md) | update | Updates a bank statement in Veryfi OCR. |
| [Update Business Card](actions/update-business-card.md) | update | Updates a business card in Veryfi OCR. |
| [Update Check](actions/update-check.md) | update | Updates a check in Veryfi OCR. |
| [Update Document](actions/update-document.md) | update | Updates a document in Veryfi OCR. |
| [Update Document Line Item](actions/update-document-line-item.md) | update | Updates a document line item in Veryfi OCR. |
| [Update Markdown Document](actions/update-markdown-document.md) | update | Updates a markdown document in Veryfi OCR. |
| [Update W-2](actions/update-w2.md) | update | Updates a W-2 in Veryfi OCR. |
| [Update W-8BEN-E](actions/update-w8ben-e.md) | update | Updates a W-8BEN-E in Veryfi OCR. |
| [Update W-9](actions/update-w9.md) | update | Updates a W-9 in Veryfi OCR. |

