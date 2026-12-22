# <img src="https://images.mindcloud.co/apps/icons/clicksign_1773847275605.png" alt="Clicksign logo" width="28" height="28"> Clicksign: Universal API

Create envelopes, manage signers, and send documents for signature

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clicksign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.clicksign.com
- **Vendor API docs:** https://developers.clicksign.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Envelopes](actions/list-envelopes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clicksign/actions/list-envelopes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a document in a Clicksign envelope. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Clicksign. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Clicksign. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from a Clicksign envelope. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Clicksign. |

### Document Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Document Events](actions/list-document-events.md) | read | Retrieves events for a Clicksign document. |

### Envelope

| Action | Operation | Description |
| --- | --- | --- |
| [Create Envelope](actions/create-envelope.md) | create | Creates an envelope in Clicksign. |
| [Delete Envelope](actions/delete-envelope.md) | delete | Deletes an existing envelope from Clicksign. |
| [Get Envelope](actions/get-envelope.md) | read | Retrieves an envelope from Clicksign. |
| [List Envelopes](actions/list-envelopes.md) | read | Retrieves envelopes from Clicksign. |
| [Update Envelope](actions/update-envelope.md) | update | Updates an existing envelope in Clicksign. |

### Envelope Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Envelope Document Events](actions/list-envelope-document-events.md) | read | Retrieves events for a Clicksign envelope. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Notify Envelope Signers](actions/notify-envelope-signers.md) | create | Notifies signers for a Clicksign envelope. |

### Requirement

| Action | Operation | Description |
| --- | --- | --- |
| [Create Authentication Requirement](actions/create-authentication-requirement.md) | create | Creates an authentication requirement in Clicksign. |
| [Create Bulk Requirements](actions/create-bulk-requirements.md) | create | Creates bulk requirements in a Clicksign envelope. |
| [Create Qualification Requirement](actions/create-qualification-requirement.md) | create | Creates a qualification requirement in Clicksign. |
| [Delete Requirement](actions/delete-requirement.md) | delete | Deletes an existing requirement from Clicksign. |
| [Get Requirement](actions/get-requirement.md) | read | Retrieves a requirement from Clicksign. |
| [List Requirements](actions/list-requirements.md) | read | Retrieves requirements from a Clicksign envelope. |

### Signer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Signer](actions/create-signer.md) | create | Creates a signer in a Clicksign envelope. |
| [Delete Signer](actions/delete-signer.md) | delete | Deletes an existing signer from Clicksign. |
| [Get Signer](actions/get-signer.md) | read | Retrieves a signer from Clicksign. |
| [List Signers](actions/list-signers.md) | read | Retrieves signers from a Clicksign envelope. |

