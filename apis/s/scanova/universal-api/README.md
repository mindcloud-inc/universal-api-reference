# <img src="https://images.mindcloud.co/apps/icons/purple-logo-rounded-clean-4096_1790794446158.png" alt="Scanova logo" width="28" height="28"> Scanova: Universal API

Generate, manage, and analyze QR codes programmatically with Scanova, including QR code management, lead lists, user access, and analytics.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scanova/latest
- **Category:** Marketing
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://scanova.io
- **Vendor API docs:** https://docs.scanova.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Account Statistics](actions/account-statistics.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scanova/actions/account-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Accountstatistics

| Action | Operation | Description |
| --- | --- | --- |
| [Account Statistics](actions/account-statistics.md) | read |  |

### Leadlist

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Lead List](actions/delete-lead-list.md) | delete |  |
| [List Lead Lists](actions/list-lead-lists.md) | read |  |
| [Retrieve Lead List](actions/retrieve-lead-list.md) | read |  |
| [Update Lead List](actions/update-lead-list.md) | update |  |

### Qranalytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get QR Code Analytics](actions/get-qr-code-analytics.md) | read |  |

### Qranalyticsexport

| Action | Operation | Description |
| --- | --- | --- |
| [Export Analytics Data](actions/export-analytics-data.md) | read |  |

### Qrcategory

| Action | Operation | Description |
| --- | --- | --- |
| [Get QR Code Categories](actions/get-qr-code-categories.md) | read |  |

### Qrcode

| Action | Operation | Description |
| --- | --- | --- |
| [Attach Or Detach Lead List](actions/attach-or-detach-lead-list.md) | update |  |
| [Create QR Code](actions/create-qr-code.md) | create |  |
| [Delete QR Code](actions/delete-qr-code.md) | delete |  |
| [Download QR Code](actions/download-qr-code.md) | read |  |
| [Download QR Code (Printable)](actions/download-qr-code-printable.md) | read |  |
| [Get QR Code List](actions/get-qr-code-list.md) | read |  |
| [Update QR Code](actions/update-qr-code.md) | update |  |
| [Validate QR Code Info Data](actions/validate-qr-code-info-data.md) | read |  |

### Qrrawscanexport

| Action | Operation | Description |
| --- | --- | --- |
| [Export Raw Scan Data](actions/export-raw-scan-data.md) | read |  |

### Shareduser

| Action | Operation | Description |
| --- | --- | --- |
| [Add New User](actions/add-new-user.md) | create |  |
| [Get User Details](actions/get-user-details.md) | read |  |
| [Get User List](actions/get-user-list.md) | read |  |
| [Remove User](actions/remove-user.md) | delete |  |
| [Update User Role](actions/update-user-role.md) | update |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create |  |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [Get Tags](actions/get-tags.md) | read |  |
| [Update Tag](actions/update-tag.md) | update |  |

### Trashqrcode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trash QR Codes](actions/get-trash-qr-codes.md) | read |  |
| [Permanently Delete QR Code](actions/permanently-delete-qr-code.md) | delete |  |
| [Restore QR Code From Trash](actions/restore-qr-code-from-trash.md) | update |  |

### Userrole

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Roles List](actions/get-user-roles-list.md) | read |  |

