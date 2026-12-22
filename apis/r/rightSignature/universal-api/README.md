# <img src="https://images.mindcloud.co/apps/icons/right-signature_1774036658691.png" alt="RightSignature logo" width="28" height="28"> RightSignature: Universal API

Send, sign, and manage documents, reusable templates, and signature workflows with RightSignature.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rightSignature/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sharefile.com/rightsignature
- **Vendor API docs:** https://api.rightsignature.com/documentation/getting_started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Me](actions/get-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rightSignature/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Request OAuth Access Token](actions/request-oauth-access-token.md) | create | Requests a RightSignature OAuth access token. |
| [Revoke OAuth Access Token](actions/revoke-oauth-access-token.md) | create | Revokes a RightSignature OAuth access token. |

### Archived Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Archived Document By Original GUID](actions/get-archived-document-by-original-guid.md) | read | Retrieves an archived RightSignature document by original GUID. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a specific document from RightSignature. |
| [List Documents](actions/list-documents.md) | read | Retrieves available documents from your RightSignature account. |
| [Share Document](actions/share-document.md) | create | Shares a document in RightSignature with new recipients. |
| [Update Document PIN](actions/update-document-pin.md) | update | Updates the PIN for an existing RightSignature document. |
| [Update Document Tags](actions/update-document-tags.md) | create | Replaces tags on an existing RightSignature document. |
| [Void Document](actions/void-document.md) | create | Voids an existing document in RightSignature. |

### Oauth Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [Request OAuth Authorization Code](actions/request-oauth-authorization-code.md) | read | Requests a RightSignature OAuth authorization code. |

### Reusable Template

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Reusable Template](actions/delete-reusable-template.md) | delete | Deletes a reusable template from RightSignature. |
| [Embed Document From Reusable Template](actions/embed-document-from-reusable-template.md) | create | Creates an embeddable document from a RightSignature reusable template. |
| [Get Reusable Template](actions/get-reusable-template.md) | read | Retrieves a specific reusable template from RightSignature. |
| [List Reusable Templates](actions/list-reusable-templates.md) | read | Retrieves reusable templates from your RightSignature account. |
| [Merge And Send Document](actions/merge-and-send-document.md) | create | Creates and sends a document from a RightSignature reusable template. |
| [Prepare Document From Reusable Template](actions/prepare-document-from-reusable-template.md) | create | Prepares a document from a RightSignature reusable template. |
| [Send Document From Reusable Template](actions/send-document-from-reusable-template.md) | create | Sends a document from a RightSignature reusable template. |

### Reusable Template Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Or Update Reusable Template Tags](actions/add-or-update-reusable-template-tags.md) | update | Adds or updates tags on a RightSignature reusable template. |
| [Delete Reusable Template Tag](actions/delete-reusable-template-tag.md) | delete | Deletes a tag from a RightSignature reusable template. |
| [List Reusable Template Tags](actions/list-reusable-template-tags.md) | read | Retrieves tags for a RightSignature reusable template. |
| [Replace Reusable Template Tags](actions/replace-reusable-template-tags.md) | create | Replaces tags on a RightSignature reusable template. |

### Sending Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sending Request](actions/create-sending-request.md) | create | Creates a RightSignature sending request for a one-off document. |
| [Get Sending Request](actions/get-sending-request.md) | read | Retrieves a RightSignature sending request status. |
| [Mark Sending Request Uploaded](actions/mark-sending-request-uploaded.md) | create | Marks a RightSignature sending request upload as complete. |

### Signer

| Action | Operation | Description |
| --- | --- | --- |
| [Send Signer Reminder](actions/send-signer-reminder.md) | create | Sends a reminder email to a pending RightSignature signer. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Me](actions/get-me.md) | read | Retrieves the authenticated RightSignature user profile. |

