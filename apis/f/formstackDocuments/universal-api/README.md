# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-03-12-as-21_1773361515402.png" alt="Formstack Documents logo" width="28" height="28"> Formstack Documents: Universal API

Formstack Documents: Create, merge, and deliver automated documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formstackDocuments/latest
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.formstack.com/products/documents
- **Vendor API docs:** https://www.webmerge.me/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents](actions/list-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formstackDocuments/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Data Route

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Route](actions/create-data-route.md) | create | Creates a new data route in Formstack Documents. |
| [Create Data Route Delivery](actions/create-data-route-delivery.md) | create | Creates a data route delivery in Formstack Documents. |
| [Delete Data Route](actions/delete-data-route.md) | delete | Deletes an existing data route from Formstack Documents. |
| [Get Data Route](actions/get-data-route.md) | read | Retrieves data route details from Formstack Documents. |
| [List Data Route Deliveries](actions/list-data-route-deliveries.md) | read | Retrieves data route deliveries from Formstack Documents. |
| [List Data Route Fields](actions/list-data-route-fields.md) | read | Retrieves data route fields from Formstack Documents. |
| [List Data Route Rules](actions/list-data-route-rules.md) | read | Retrieves data route rules from Formstack Documents. |
| [List Data Routes](actions/list-data-routes.md) | read | Retrieves data routes from Formstack Documents. |
| [Merge Data Route](actions/merge-data-route.md) | create | Merges data through a data route in Formstack Documents. |
| [Update Data Route](actions/update-data-route.md) | update | Updates an existing data route in Formstack Documents. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Document](actions/copy-document.md) | create | Creates a copy of a document in Formstack Documents. |
| [Create Document](actions/create-document.md) | create | Creates a new document in Formstack Documents. |
| [Create Document Delivery](actions/create-document-delivery.md) | create | Creates a document delivery in Formstack Documents. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Formstack Documents. |
| [Get Document](actions/get-document.md) | read | Retrieves document details from Formstack Documents. |
| [Get Document File](actions/get-document-file.md) | read | Retrieves a document file from Formstack Documents. |
| [List Document Deliveries](actions/list-document-deliveries.md) | read | Retrieves document deliveries from Formstack Documents. |
| [List Document Fields](actions/list-document-fields.md) | read | Retrieves document fields from Formstack Documents. |
| [List Documents](actions/list-documents.md) | read | Retrieves a list of documents from Formstack Documents. |
| [Merge Document](actions/merge-document.md) | create | Merges data into a document in Formstack Documents. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Formstack Documents. |

### Tool

| Action | Operation | Description |
| --- | --- | --- |
| [Combine Files](actions/combine-files.md) | create | Combines files into one file in Formstack Documents. |
| [Compress PDF](actions/compress-pdf.md) | create | Compresses a PDF file in Formstack Documents. |
| [Convert File to PDF](actions/convert-file-to-pdf.md) | create | Converts a file to PDF in Formstack Documents. |
| [Encrypt PDF](actions/encrypt-pdf.md) | create | Encrypts a PDF file in Formstack Documents. |
| [Split PDF](actions/split-pdf.md) | create | Splits a PDF file in Formstack Documents. |

