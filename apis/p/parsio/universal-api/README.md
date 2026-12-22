# <img src="https://images.mindcloud.co/apps/icons/parsio_1773857313532.png" alt="Parsio logo" width="28" height="28"> Parsio: Universal API

Parse emails, documents, and PDFs into structured data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/parsio/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.parsio.io
- **Vendor API docs:** https://help.parsio.io/public-api/parsio-public-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Mailboxes](actions/list-mailboxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/parsio/actions/list-mailboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Collected Email

| Action | Operation | Description |
| --- | --- | --- |
| [List Collected Emails](actions/list-collected-emails.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create HTML or Text Document](actions/create-html-or-text-document.md) | create |  |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Parse Document](actions/parse-document.md) | update |  |
| [Skip Documents](actions/skip-documents.md) | update |  |
| [Upload Document File](actions/upload-document-file.md) | create |  |

### Mailbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailbox](actions/create-mailbox.md) | create |  |
| [Delete Mailbox](actions/delete-mailbox.md) | delete |  |
| [Get Mailbox](actions/get-mailbox.md) | read |  |
| [List Mailboxes](actions/list-mailboxes.md) | read |  |
| [Update Mailbox](actions/update-mailbox.md) | update |  |

### Parsed Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Parsed Data](actions/get-parsed-data.md) | read |  |

### Table Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Table Fields](actions/list-table-fields.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Templates](actions/delete-templates.md) | delete |  |
| [Disable Templates](actions/disable-templates.md) | update |  |
| [Enable Templates](actions/enable-templates.md) | update |  |
| [Get Template](actions/get-template.md) | read |  |
| [List Templates](actions/list-templates.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhooks](actions/delete-webhooks.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

