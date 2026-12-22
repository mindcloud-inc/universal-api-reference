# <img src="https://images.mindcloud.co/apps/icons/images-32_1774902907722.png" alt="fynk logo" width="28" height="28"> fynk: Universal API

Create and manage fynk documents, templates, metadata, signatories, parties, file storage, comments, and document stage transitions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fynk/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fynk.com
- **Vendor API docs:** https://app.fynk.com/v1/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current API Token Details](actions/get-current-api-token-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fynk/actions/get-current-api-token-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current API Token Details](actions/get-current-api-token-details.md) | read | Retrieves the current API token details from fynk. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Comment](actions/get-document-comment.md) | read | Retrieves a document comment from fynk. |
| [List Document Comments](actions/list-document-comments.md) | read | Retrieves comments for a document in fynk. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document From PDF](actions/create-document-from-pdf.md) | create | Creates a new document from a PDF in fynk. |
| [Create Document From Template](actions/create-document-from-template.md) | create | Creates a new document from a template in fynk. |
| [Download Latest Revision PDF](actions/download-latest-revision-pdf.md) | read | Retrieves the latest revision PDF from fynk. |
| [Get Document](actions/get-document.md) | read | Retrieves detailed information for a document from fynk. |
| [Get Latest Revision PDF Details](actions/get-latest-revision-pdf-details.md) | read | Retrieves the latest revision PDF details from fynk. |
| [List Documents](actions/list-documents.md) | read | Retrieves a list of documents from fynk. |
| [Move Document To Done Stage](actions/move-document-to-done-stage.md) | update | Moves a document to the done stage in fynk. |
| [Move Document To Review Stage](actions/move-document-to-review-stage.md) | update | Moves a document to the review stage in fynk. |
| [Move Document To Signing Stage](actions/move-document-to-signing-stage.md) | update | Moves a document to the signing stage in fynk. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in fynk. |

### Document File Storage Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document File Storage Upload URL](actions/create-document-file-storage-upload-url.md) | create | Creates a document file storage upload URL in fynk. |

### Document Pdf Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document PDF Upload URL](actions/create-document-pdf-upload-url.md) | create | Creates a document PDF upload URL in fynk. |

### Dynamic Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Dynamic Fields](actions/list-document-dynamic-fields.md) | read | Retrieves dynamic fields for a document in fynk. |
| [Update Document Dynamic Field](actions/update-document-dynamic-field.md) | update | Updates a document dynamic field in fynk. |

### Linked Document

| Action | Operation | Description |
| --- | --- | --- |
| [Link Documents](actions/link-documents.md) | create | Creates a linked document relationship in fynk. |
| [List Linked Documents](actions/list-linked-documents.md) | read | Retrieves linked documents for a document in fynk. |
| [Unlink Documents](actions/unlink-documents.md) | delete | Deletes a linked document relationship from fynk. |

### Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [List Metadata](actions/list-metadata.md) | read | Retrieves available metadata fields from fynk. |

### Metadata Value

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Metadata Value](actions/create-document-metadata-value.md) | create | Creates a document metadata value in fynk. |
| [Delete Document Metadata Value](actions/delete-document-metadata-value.md) | delete | Deletes a document metadata value from fynk. |
| [List Document Metadata Values](actions/list-document-metadata-values.md) | read | Retrieves metadata values for a document in fynk. |
| [Update Document Metadata Value](actions/update-document-metadata-value.md) | update | Updates a document metadata value in fynk. |

### Party

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Party](actions/create-document-party.md) | create | Creates a document party in fynk. |
| [List Document Parties](actions/list-document-parties.md) | read | Retrieves parties for a document in fynk. |
| [Update Document Party](actions/update-document-party.md) | update | Updates a document party in fynk. |

### Signatory

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Signatory](actions/create-document-signatory.md) | create | Creates a document signatory in fynk. |
| [Delete Document Signatory](actions/delete-document-signatory.md) | delete | Deletes a document signatory from fynk. |
| [List Document Signatories](actions/list-document-signatories.md) | read | Retrieves signatories for a document in fynk. |
| [Set Signing Order](actions/set-signing-order.md) | update | Updates signing order for a document in fynk. |
| [Update Document Signatory](actions/update-document-signatory.md) | update | Updates a document signatory in fynk. |

### Stored File

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Stored File](actions/create-document-stored-file.md) | create | Creates a stored file for a document in fynk. |
| [Get Document Stored File](actions/get-document-stored-file.md) | read | Retrieves a stored file from fynk. |
| [List Document Stored Files](actions/list-document-stored-files.md) | read | Retrieves stored files for a document in fynk. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Retrieves a list of tags from fynk. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves detailed template information from fynk. |
| [List Templates](actions/list-templates.md) | read | Retrieves a list of templates from fynk. |

