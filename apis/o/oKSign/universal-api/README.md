# <img src="https://images.mindcloud.co/apps/icons/images-29_1776983971092.png" alt="OKSign logo" width="28" height="28"> OKSign: Universal API

OKSign provides REST APIs for uploading documents, defining signing forms, sending notifications, retrieving signed documents and metadata, managing contacts, and checking account credits for OK!Sign e-signature workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oKSign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://oksign.be/en/
- **Vendor API docs:** https://www.oksign.be/public/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Document Exists](actions/check-document-exists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oKSign/actions/check-document-exists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Audit Trail

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Audit Trail](actions/retrieve-audit-trail.md) | read | Retrieves an audit trail report from OKSign. |

### Briefcase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Briefcase](actions/create-briefcase.md) | create | Creates a new briefcase in OKSign. |
| [Remove Briefcase](actions/remove-briefcase.md) | delete | Deletes a briefcase from OKSign. |
| [Retrieve Briefcase](actions/retrieve-briefcase.md) | read | Retrieves a briefcase from OKSign. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Contacts](actions/remove-contacts.md) | delete | Deletes contacts from OKSign. |
| [Retrieve Contacts](actions/retrieve-contacts.md) | read | Retrieves contacts from OKSign. |
| [Upload Contacts](actions/upload-contacts.md) | create | Creates or updates contacts in OKSign. |

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Credits](actions/retrieve-credits.md) | read | Retrieves credit details from OKSign. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Check Document Exists](actions/check-document-exists.md) | read | Retrieves document existence details from OKSign. |
| [List Active Documents](actions/list-active-documents.md) | read | Retrieves active documents from OKSign. |
| [List Signed Documents](actions/list-signed-documents.md) | read | Retrieves signed documents from OKSign. |
| [Remove Document](actions/remove-document.md) | delete | Deletes a document from OKSign. |
| [Retrieve Document](actions/retrieve-document.md) | read | Retrieves a document from OKSign. |
| [Upload Document](actions/upload-document.md) | create | Creates a new document in OKSign. |

### Editor Express

| Action | Operation | Description |
| --- | --- | --- |
| [Create Editor Express](actions/create-editor-express.md) | create | Creates a new Editor Express session in OKSign. |
| [Remove Editor Express](actions/remove-editor-express.md) | delete | Deletes an Editor Express session from OKSign. |
| [Retrieve Editor Express](actions/retrieve-editor-express.md) | read | Retrieves an Editor Express session from OKSign. |

### Email Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Email Attachment](actions/remove-email-attachment.md) | delete | Deletes an email attachment from OKSign. |
| [Upload Email Attachment](actions/upload-email-attachment.md) | create | Creates a new email attachment in OKSign. |

### Email Template

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Email Templates](actions/retrieve-email-templates.md) | read | Retrieves email templates from OKSign. |

### Form Descriptor

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Form Descriptor](actions/retrieve-form-descriptor.md) | read | Retrieves a form descriptor from OKSign. |
| [Upload Form Descriptor](actions/upload-form-descriptor.md) | create | Creates a new form descriptor in OKSign. |

### Linked List

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Linked List](actions/retrieve-linked-list.md) | read | Retrieves linked document identifiers from OKSign. |

### Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Metadata](actions/retrieve-metadata.md) | read | Retrieves document metadata from OKSign. |

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Notifications](actions/upload-notifications.md) | create | Creates new notifications in OKSign. |

### Organization Token Info

| Action | Operation | Description |
| --- | --- | --- |
| [Update Organization Token Info](actions/update-organization-token-info.md) | update | Updates organization token info in OKSign. |

### Sign Express

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sign Express](actions/create-sign-express.md) | create | Creates a new Sign Express request in OKSign. |
| [Remove Sign Express](actions/remove-sign-express.md) | delete | Deletes a Sign Express request from OKSign. |
| [Retrieve Sign Express](actions/retrieve-sign-express.md) | read | Retrieves a Sign Express request from OKSign. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Users](actions/retrieve-users.md) | read | Retrieves users from OKSign. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook errors from OKSign. |

