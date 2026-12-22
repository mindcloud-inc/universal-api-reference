# <img src="https://images.mindcloud.co/apps/icons/favicon-api-doc-skribble-com-48x48_1777914561873.png" alt="Skribble Sign logo" width="28" height="28"> Skribble Sign: Universal API

Create, manage, send, track, and download Skribble documents, signature requests, seals, and Send-To signing links through the Skribble API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/skribbleSign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.skribble.com/
- **Vendor API docs:** https://api-doc.skribble.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get System Health](actions/get-system-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribbleSign/actions/get-system-health/run" \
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
| [Login](actions/login.md) | create | Creates a bearer token in Skribble Sign. |

### Document Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document Page Preview](actions/get-document-page-preview.md) | read | Retrieves a document page preview from Skribble Sign. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Skribble Sign. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Skribble Sign. |
| [Download Document Content](actions/download-document-content.md) | read | Retrieves document content from Skribble Sign. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Skribble Sign. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Skribble Sign. |

### Seals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Seal](actions/create-seal.md) | create | Creates a new seal in Skribble Sign. |

### Send-to

| Action | Operation | Description |
| --- | --- | --- |
| [Create Send-To](actions/create-send-to.md) | create | Creates a new Send-To request in Skribble Sign. |
| [Delete Send-To](actions/delete-send-to.md) | delete | Deletes an existing Send-To request from Skribble Sign. |
| [Download Send-To Document](actions/download-send-to-document.md) | read | Retrieves a Send-To document from Skribble Sign. |
| [Track Send-To Status](actions/track-send-to-status.md) | read | Retrieves Send-To delivery status from Skribble Sign. |

### Signature Activities

| Action | Operation | Description |
| --- | --- | --- |
| [List Signature Activities](actions/list-signature-activities.md) | read | Retrieves signature activities from Skribble Sign. |

### Signature Request Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Signature Request Attachment](actions/add-signature-request-attachment.md) | create | Adds an attachment to a signature request in Skribble Sign. |
| [Download Signature Request Attachment](actions/download-signature-request-attachment.md) | read | Retrieves a signature request attachment from Skribble Sign. |
| [Remove Signature Request Attachment](actions/remove-signature-request-attachment.md) | delete | Deletes a signature request attachment from Skribble Sign. |

### Signature Request Callbacks

| Action | Operation | Description |
| --- | --- | --- |
| [List Signature Request Callbacks](actions/list-signature-request-callbacks.md) | read | Retrieves signature request callbacks from Skribble Sign. |

### Signature Request Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signature Request Report](actions/get-signature-request-report.md) | read | Retrieves a signature request report from Skribble Sign. |

### Signature Request Signers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Signature Request Signer](actions/add-signature-request-signer.md) | create | Adds a signer to a signature request in Skribble Sign. |
| [Remove Signature Request Signer](actions/remove-signature-request-signer.md) | delete | Deletes a signature request signer from Skribble Sign. |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signature Request](actions/create-signature-request.md) | create | Creates a new signature request in Skribble Sign. |
| [Delete Signature Request](actions/delete-signature-request.md) | delete | Deletes an existing signature request from Skribble Sign. |
| [Get Signature Request](actions/get-signature-request.md) | read | Retrieves a signature request from Skribble Sign. |
| [Get Signature Requests By Bulk](actions/get-signature-requests-by-bulk.md) | read | Retrieves signature requests by bulk ID in Skribble Sign. |
| [List Signature Requests](actions/list-signature-requests.md) | read | Retrieves signature requests from Skribble Sign. |
| [Remind Signature Request Signers](actions/remind-signature-request-signers.md) | update | Sends reminder emails for signature request signers in Skribble Sign. |
| [Update Signature Request Signers](actions/update-signature-request-signers.md) | update | Updates signature request signers in Skribble Sign. |
| [Withdraw Signature Request](actions/withdraw-signature-request.md) | update | Withdraws a signature request in Skribble Sign. |

### System Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Health](actions/get-system-health.md) | read | Retrieves system health from Skribble Sign. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Signature Qualities](actions/get-user-signature-qualities.md) | read | Retrieves user signature qualities from Skribble Sign. |
| [Get User Signature Qualities Detail](actions/get-user-signature-qualities-detail.md) | read | Retrieves detailed user signature qualities from Skribble Sign. |

