# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-23-at-17_1774296598367.png" alt="Sign.Plus logo" width="28" height="28"> Sign.Plus: Universal API

Send, sign, and manage envelopes, templates, and signed documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/signPlus/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sign.plus
- **Vendor API docs:** https://apidoc.sign.plus/get-started/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Envelopes](actions/list-envelopes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signPlus/actions/list-envelopes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Annotation

| Action | Operation | Description |
| --- | --- | --- |
| [Add Envelope Annotation](actions/add-envelope-annotation.md) | create |  |
| [List Envelope Annotations](actions/list-envelope-annotations.md) | read |  |

### Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Envelope Certificate](actions/get-envelope-certificate.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Add Envelope Document](actions/add-envelope-document.md) | create |  |
| [Get Envelope Document](actions/get-envelope-document.md) | read |  |
| [List Envelope Documents](actions/list-envelope-documents.md) | read |  |

### Envelope

| Action | Operation | Description |
| --- | --- | --- |
| [Add Envelope Signing Steps](actions/add-envelope-signing-steps.md) | update |  |
| [Create Envelope](actions/create-envelope.md) | create |  |
| [Create Envelope from Template](actions/create-envelope-from-template.md) | create |  |
| [Duplicate Envelope](actions/duplicate-envelope.md) | create |  |
| [Get Envelope](actions/get-envelope.md) | read |  |
| [List Envelopes](actions/list-envelopes.md) | read |  |
| [Rename Envelope](actions/rename-envelope.md) | update |  |
| [Send Envelope](actions/send-envelope.md) | update |  |
| [Set Envelope Comment](actions/set-envelope-comment.md) | update |  |
| [Set Envelope Dynamic Fields](actions/set-envelope-dynamic-fields.md) | update |  |
| [Set Envelope Expiration Date](actions/set-envelope-expiration-date.md) | update |  |
| [Set Envelope Legality Level](actions/set-envelope-legality-level.md) | update |  |
| [Set Envelope Notification](actions/set-envelope-notification.md) | update |  |
| [Void Envelope](actions/void-envelope.md) | update |  |

### Signed Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signed Document](actions/get-signed-document.md) | read |  |
| [List Signed Documents](actions/list-signed-documents.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [Get Template](actions/get-template.md) | read |  |

