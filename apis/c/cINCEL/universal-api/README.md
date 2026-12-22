# <img src="https://images.mindcloud.co/apps/icons/id-rd1ph-qkj-logos_1775759708736.jpeg" alt="CINCEL logo" width="28" height="28"> CINCEL: Universal API

Create, sign, and manage documents and signature workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cINCEL/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cincel.digital
- **Vendor API docs:** https://docs.cincel.digital/v3/digital-signature

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List User Teams](actions/list-user-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-user-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": 1
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Audit Trail Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Download Audit Trail PDF](actions/download-audit-trail-pdf.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |

### Credit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team Credits](actions/get-team-credits.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [List User Documents](actions/list-user-documents.md) | read |  |

### Document Evidence Zip

| Action | Operation | Description |
| --- | --- | --- |
| [Download Document Evidence ZIP](actions/download-document-evidence-zip.md) | read |  |

### Document Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Download Original Document PDF](actions/download-original-document-pdf.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Update Folder](actions/update-folder.md) | update |  |

### Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document Invite](actions/create-document-invite.md) | create |  |
| [Delete Document Invite](actions/delete-document-invite.md) | delete |  |
| [Get Document Invite](actions/get-document-invite.md) | read |  |
| [List Document Invites](actions/list-document-invites.md) | read |  |
| [Update Document Invite](actions/update-document-invite.md) | update |  |

### Invite Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Send Invite Reminder](actions/send-invite-reminder.md) | read |  |

### Signed Document Pdf

| Action | Operation | Description |
| --- | --- | --- |
| [Download Signed Document PDF](actions/download-signed-document-pdf.md) | read |  |

### Signing Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invite Signing Token](actions/get-invite-signing-token.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read |  |
| [List User Teams](actions/list-user-teams.md) | read |  |

### Team Signed Documents Zip

| Action | Operation | Description |
| --- | --- | --- |
| [Download Team Signed Documents ZIP](actions/download-team-signed-documents-zip.md) | read |  |

### Timestamp Artifact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Timestamp Or Certificate Artifact](actions/get-timestamp-or-certificate-artifact.md) | read |  |

### Token

| Action | Operation | Description |
| --- | --- | --- |
| [Exchange OTP For JWT](actions/exchange-otp-for-jwt.md) | read |  |
| [Request OTP](actions/request-otp.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Users](actions/list-team-users.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

