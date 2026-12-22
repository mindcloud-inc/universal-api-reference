# <img src="https://images.mindcloud.co/apps/icons/paperless-icon_1775747354661.png" alt="Paperless logo" width="28" height="28"> Paperless: Universal API

Paperless lets you create, send, track, and manage digital documents, templates, submissions, blobs, and webhook subscriptions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/paperless/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 38
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.paperless.io
- **Vendor API docs:** https://developers.paperless.io/docs/api/f935d3abd73dd-getting-started-with-the-paperless-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperless/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (38)

### Blob

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blob](actions/create-blob.md) | create |  |
| [Create Blob For Attachment](actions/create-blob-for-attachment.md) | create |  |
| [Create Blob For Image](actions/create-blob-for-image.md) | create |  |
| [Create Blob For PDF](actions/create-blob-for-pdf.md) | create |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Advanced Document](actions/create-advanced-document.md) | create |  |
| [Create Document](actions/create-document.md) | create |  |
| [Create Document From PDF](actions/create-document-from-pdf.md) | create |  |
| [Create Document From Template](actions/create-document-from-template.md) | create |  |
| [Create Document With Email Content](actions/create-document-with-email-content.md) | create |  |
| [Create Document With Form Fields](actions/create-document-with-form-fields.md) | create |  |
| [Create Document With Hidden Blocks](actions/create-document-with-hidden-blocks.md) | create |  |
| [Create Document With Redirect URL](actions/create-document-with-redirect-url.md) | create |  |
| [Create Document With Reminder Settings](actions/create-document-with-reminder-settings.md) | create |  |
| [Create Document With Signature Fields](actions/create-document-with-signature-fields.md) | create |  |
| [Create Document With Variables](actions/create-document-with-variables.md) | create |  |
| [Create Document With Visible Blocks](actions/create-document-with-visible-blocks.md) | create |  |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Set Document Email Content](actions/set-document-email-content.md) | update |  |
| [Update Document](actions/update-document.md) | update |  |
| [Update Document Block Visibility](actions/update-document-block-visibility.md) | update |  |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Submission](actions/get-submission.md) | read |  |
| [List Submissions](actions/list-submissions.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Created Webhook](actions/create-document-created-webhook.md) | create |  |
| [Create Document Updated Webhook](actions/create-document-updated-webhook.md) | create |  |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Document Created Webhooks](actions/list-document-created-webhooks.md) | read |  |
| [List Document Updated Webhooks](actions/list-document-updated-webhooks.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [List Webhooks By Event](actions/list-webhooks-by-event.md) | read |  |
| [Update Document Created Webhook](actions/update-document-created-webhook.md) | update |  |
| [Update Document Updated Webhook](actions/update-document-updated-webhook.md) | update |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

