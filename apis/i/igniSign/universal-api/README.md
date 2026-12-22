# <img src="https://images.mindcloud.co/apps/icons/ignisign-icon-square_1775662039114.png" alt="IgniSign logo" width="28" height="28"> IgniSign: Universal API

IgniSign is an e-signature platform for managing signers, documents, signature requests, webhooks, and application users over the IgniSign REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/igniSign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ignisign.io
- **Vendor API docs:** https://ignisign.io/docs/quick-start/backend-integration/REST_API_Integration

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Application Context](actions/get-application-context.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/get-application-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (41)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Context](actions/get-application-context.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Check Document Authenticity](actions/check-document-authenticity.md) | read |  |
| [Create Document](actions/create-document.md) | create |  |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Delete Document Content](actions/delete-document-content.md) | delete |  |
| [Download Low-Level Signature Proof](actions/download-low-level-signature-proof.md) | read |  |
| [Download Original Document](actions/download-original-document.md) | read |  |
| [Download Signature by Type](actions/download-signature-by-type.md) | read |  |
| [Get Document](actions/get-document.md) | read |  |
| [Get Document Context](actions/get-document-context.md) | read |  |
| [Get Signature Images](actions/get-signature-images.md) | read |  |
| [Update Document](actions/update-document.md) | update |  |
| [Upload Document Content Data JSON](actions/upload-document-content-data-json.md) | update |  |
| [Upload Document Content File](actions/upload-document-content-file.md) | update |  |
| [Upload Private Document Content](actions/upload-private-document-content.md) | update |  |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Close Signature Request](actions/close-signature-request.md) | update |  |
| [Create Signature Request in One Call](actions/create-signature-request-in-one-call.md) | create |  |
| [Get Signature Request Context](actions/get-signature-request-context.md) | read |  |
| [Initialize Signature Request](actions/initialize-signature-request.md) | create |  |
| [List Signature Requests](actions/list-signature-requests.md) | read |  |
| [Publish Signature Request](actions/publish-signature-request.md) | update |  |
| [Update Signature Request](actions/update-signature-request.md) | update |  |

### Signer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signer](actions/create-signer.md) | create |  |
| [Get Signer Details](actions/get-signer-details.md) | read |  |
| [Get Signer Summary](actions/get-signer-summary.md) | read |  |
| [Revoke Signer](actions/revoke-signer.md) | delete |  |
| [Search Signers](actions/search-signers.md) | read |  |
| [Search Signers by Filters](actions/search-signers-by-filters.md) | read |  |
| [Update Signer](actions/update-signer.md) | update |  |

### Signer Input Constraint

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signer Input Constraints](actions/get-signer-input-constraints.md) | read |  |

### Signer Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signer Profile](actions/get-signer-profile.md) | read |  |
| [List Signer Profiles](actions/list-signer-profiles.md) | read |  |

### Signer Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Regenerate Signer Authentication Secret](actions/regenerate-signer-authentication-secret.md) | update |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Endpoint](actions/create-webhook-endpoint.md) | create |  |
| [Delete Webhook Endpoint](actions/delete-webhook-endpoint.md) | delete |  |
| [List Webhook Endpoints](actions/list-webhook-endpoints.md) | read |  |
| [Update Webhook Endpoint](actions/update-webhook-endpoint.md) | update |  |

### Webhook Events

| Action | Operation | Description |
| --- | --- | --- |
| [Check Webhook Event Token](actions/check-webhook-event-token.md) | read |  |
| [Get Webhook Event](actions/get-webhook-event.md) | read |  |
| [List Webhook Events](actions/list-webhook-events.md) | read |  |
| [Resend Webhook Event](actions/resend-webhook-event.md) | update |  |

