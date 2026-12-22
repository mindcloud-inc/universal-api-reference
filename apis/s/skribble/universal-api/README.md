# <img src="https://images.mindcloud.co/apps/icons/images_1774977261828.png" alt="Skribble logo" width="28" height="28"> Skribble: Universal API

Skribble lets teams create, send, track, and manage e-signature workflows, documents, seals, reports, and callback-driven signing operations through the public API v2.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/skribble/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.skribble.com/
- **Vendor API docs:** https://api-doc.skribble.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Signature Requests](actions/list-signature-requests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribble/actions/list-signature-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Authentication Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Login](actions/login.md) | create | Creates an API access token in Skribble. |

### Document Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Page Preview](actions/get-document-page-preview.md) | read | Retrieves a preview image for a document page in Skribble. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a document in Skribble from a PDF upload. |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Skribble or removes your access. |
| [Download Document Content](actions/download-document-content.md) | read | Retrieves a document's PDF content from Skribble. |
| [Get Document](actions/get-document.md) | read | Retrieves document metadata from Skribble. |
| [List Documents](actions/list-documents.md) | read | Retrieves accessible documents from Skribble. |

### Seals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Seal](actions/create-seal.md) | create | Creates a sealed document in Skribble. |

### Send-to

| Action | Operation | Description |
| --- | --- | --- |
| [Create Send-To](actions/create-send-to.md) | create | Creates a Send-To signing request in Skribble. |
| [Delete Send-To](actions/delete-send-to.md) | delete | Deletes a Send-To request from Skribble. |
| [Download Send-To Document](actions/download-send-to-document.md) | read | Retrieves the current document for a Send-To request in Skribble. |
| [Track Send-To Status](actions/track-send-to-status.md) | read | Retrieves the status of a Send-To request in Skribble. |

### Signature Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Signature Activities](actions/list-signature-activities.md) | read | Retrieves signature activities for a business from Skribble. |

### Signature Request Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Signature Request Attachment](actions/add-signature-request-attachment.md) | create | Adds an attachment to a signature request in Skribble. |
| [Download Signature Request Attachment](actions/download-signature-request-attachment.md) | read | Retrieves an attachment from a signature request in Skribble. |
| [Remove Signature Request Attachment](actions/remove-signature-request-attachment.md) | delete | Removes an attachment from a signature request in Skribble. |

### Signature Request Callbacks

| Action | Operation | Description |
| --- | --- | --- |
| [List Signature Request Callbacks](actions/list-signature-request-callbacks.md) | read | Retrieves callbacks for a signature request in Skribble. |

### Signature Request Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signature Request Report](actions/get-signature-request-report.md) | read | Retrieves a signature report for a Skribble signature request. |

### Signature Request Signers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Signature Request Signer](actions/add-signature-request-signer.md) | create | Adds a signer to a signature request in Skribble. |
| [Remove Signature Request Signer](actions/remove-signature-request-signer.md) | delete | Removes a signer from a signature request in Skribble. |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signature Request](actions/create-signature-request.md) | create | Creates a signature request in Skribble. |
| [Delete Signature Request](actions/delete-signature-request.md) | delete | Deletes a signature request from Skribble or removes your access. |
| [Get Signature Request](actions/get-signature-request.md) | read | Retrieves a signature request from Skribble by ID. |
| [Get Signature Requests By Bulk](actions/get-signature-requests-by-bulk.md) | read | Retrieves multiple signature requests from Skribble by ID. |
| [List Signature Requests](actions/list-signature-requests.md) | read | Retrieves signature requests from Skribble. |
| [Remind Signature Request Signers](actions/remind-signature-request-signers.md) | update | Sends reminders to open signers in a Skribble signature request. |
| [Update Signature Request Signers](actions/update-signature-request-signers.md) | update | Updates the signer list for a signature request in Skribble. |
| [Withdraw Signature Request](actions/withdraw-signature-request.md) | update | Withdraws a signature request in Skribble. |

### System Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Health](actions/get-system-health.md) | read | Retrieves the Skribble system health status. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Signature Qualities](actions/get-user-signature-qualities.md) | read | Retrieves simplified user signature qualities from Skribble. |
| [Get User Signature Qualities Detail](actions/get-user-signature-qualities-detail.md) | read | Retrieves detailed user signature qualities from Skribble. |

