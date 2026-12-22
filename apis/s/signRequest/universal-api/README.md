# <img src="https://images.mindcloud.co/apps/icons/sign-request_1773340060722.png" alt="SignRequest logo" width="28" height="28"> SignRequest: Universal API

Send, sign, and manage documents with SignRequest

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/signRequest/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://signrequest.com
- **Vendor API docs:** https://signrequest.com/api/v1/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List SignRequests](actions/list-sign-requests.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/list-sign-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Search Documents](actions/search-documents.md) | read |  |

### Document Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Attachment](actions/create-document-attachment.md) | create |  |
| [Get Document Attachment](actions/get-document-attachment.md) | read |  |
| [List Document Attachments](actions/list-document-attachments.md) | read |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Events](actions/list-events.md) | read |  |

### Signrequest

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel SignRequest](actions/cancel-sign-request.md) | update |  |
| [Create SignRequest](actions/create-sign-request.md) | create |  |
| [Forward SignRequest](actions/forward-sign-request.md) | update |  |
| [Get SignRequest](actions/get-sign-request.md) | read |  |
| [List SignRequests](actions/list-sign-requests.md) | read |  |
| [Quick Create SignRequest](actions/quick-create-sign-request.md) | create |  |
| [Resend SignRequest](actions/resend-sign-request.md) | update |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

