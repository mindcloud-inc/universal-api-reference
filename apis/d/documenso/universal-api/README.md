# <img src="https://images.mindcloud.co/apps/icons/output-onlinepngtools_1775071732184.png" alt="Documenso logo" width="28" height="28"> Documenso: Universal API

Sign everywhere with Documenso to build document workflows, create templates, and integrate secure e-signature processes into the tools you already use.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/documenso/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://documenso.com/
- **Vendor API docs:** https://docs.documenso.com/docs/developers/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents](actions/list-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documenso/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create | Creates a new document in Documenso. |
| [Create Document From Template](actions/create-document-from-template.md) | create | Creates a document from a template in Documenso. |
| [Delete Document](actions/delete-document.md) | delete | Deletes an existing document from Documenso. |
| [Get Document](actions/get-document.md) | read | Retrieves a document from Documenso. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Documenso. |
| [Send Document](actions/send-document.md) | update | Sends an existing document in Documenso. |
| [Update Document](actions/update-document.md) | update | Updates an existing document in Documenso. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fields](actions/create-fields.md) | create | Creates fields in Documenso. |
| [Delete Field](actions/delete-field.md) | delete | Deletes an existing field from Documenso. |
| [Get Field](actions/get-field.md) | read | Retrieves a field from Documenso. |

### Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recipients](actions/create-recipients.md) | create | Creates recipients in Documenso. |
| [Delete Recipient](actions/delete-recipient.md) | delete | Deletes an existing recipient from Documenso. |
| [Get Recipient](actions/get-recipient.md) | read | Retrieves a recipient from Documenso. |
| [Update Recipients](actions/update-recipients.md) | update | Updates existing recipients in Documenso. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new template in Documenso. |
| [Delete Template](actions/delete-template.md) | delete | Deletes an existing template from Documenso. |
| [Duplicate Template](actions/duplicate-template.md) | create | Creates a duplicate template in Documenso. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Documenso. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Documenso. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in Documenso. |

