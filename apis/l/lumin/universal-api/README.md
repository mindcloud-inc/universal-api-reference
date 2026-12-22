# <img src="https://images.mindcloud.co/apps/icons/idbp7tbkv-g-logos_1775072725307.png" alt="Lumin logo" width="28" height="28"> Lumin: Universal API

Lumin: Create, edit, sign, and manage documents and agreements

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lumin/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.luminpdf.com
- **Vendor API docs:** https://developers.luminpdf.com/api/lumin-api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Information](actions/get-user-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lumin/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |

### Signature Request

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Signature Request](actions/cancel-signature-request.md) | delete |  |
| [Get Signature Request](actions/get-signature-request.md) | read |  |
| [Send Reminder Emails](actions/send-reminder-emails.md) | update |  |
| [Send Signature Request](actions/send-signature-request.md) | create |  |
| [Update Signature Request](actions/update-signature-request.md) | update |  |

### Signature Request File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read |  |
| [Download File As File URL](actions/download-file-as-file-url.md) | read |  |
| [Get Signature Request File](actions/get-signature-request-file.md) | read |  |

### Signing Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Signing Link](actions/get-signing-link.md) | read |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read |  |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Information](actions/get-workspace-information.md) | read |  |

### Workspace Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Members](actions/list-workspace-members.md) | read |  |

