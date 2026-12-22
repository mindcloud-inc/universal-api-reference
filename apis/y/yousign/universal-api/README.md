# <img src="https://images.mindcloud.co/apps/icons/yousign_1773538150579.png" alt="Yousign logo" width="28" height="28"> Yousign: Universal API

Send, track, and manage Yousign signature requests and signers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yousign/latest
- **Category:** Productivity / Legal & Contracts
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://yousign.com
- **Vendor API docs:** https://developers.yousign.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Default Workspace](actions/get-default-workspace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-default-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Yousign. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Yousign. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Yousign. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Yousign. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Add Signature Request Document](actions/add-signature-request-document.md) | create | Adds a document to a Yousign signature request. |
| [Download Signature Request Documents](actions/download-signature-request-documents.md) | read | Downloads documents from a Yousign signature request. |
| [List Signature Request Documents](actions/list-signature-request-documents.md) | read | Retrieves documents from a Yousign signature request. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Yousign. |
| [Get Label](actions/get-label.md) | read | Retrieves a label from Yousign. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Yousign. |

### Signature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Signature Request](actions/activate-signature-request.md) | update | Activates a signature request in Yousign. |
| [Cancel Signature Request](actions/cancel-signature-request.md) | update | Cancels a signature request in Yousign. |
| [Create Signature Request](actions/create-signature-request.md) | create | Creates a new signature request in Yousign. |
| [Fetch Signature Request](actions/fetch-signature-request.md) | read | Retrieves a signature request from Yousign. |
| [List Signature Requests](actions/list-signature-requests.md) | read | Retrieves signature requests from Yousign. |
| [Update Signature Request](actions/update-signature-request.md) | update | Updates an existing signature request in Yousign. |

### Signer

| Action | Operation | Description |
| --- | --- | --- |
| [Add Signature Request Signer](actions/add-signature-request-signer.md) | create | Creates a signer for a Yousign signature request. |
| [List Signature Request Signers](actions/list-signature-request-signers.md) | read | Retrieves signers from a Yousign signature request. |
| [Send Signer Reminder](actions/send-signer-reminder.md) | update | Sends a reminder to a Yousign signer. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Yousign. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Yousign. |
| [List Users](actions/list-users.md) | read | Retrieves users from Yousign. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default Workspace](actions/get-default-workspace.md) | read | Retrieves the default workspace from Yousign. |

