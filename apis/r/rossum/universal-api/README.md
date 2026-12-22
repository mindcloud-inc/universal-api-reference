# <img src="https://images.mindcloud.co/apps/icons/rossum_1774458270284.png" alt="Rossum logo" width="28" height="28"> Rossum: Universal API

Capture, validate, and automate document workflows with AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rossum/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 66
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rossum.ai/
- **Vendor API docs:** https://rossum.app/api/docs/openapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Current User](actions/retrieve-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (66)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Rossum. |
| [Retrieve Document](actions/retrieve-document.md) | read | Retrieves a document from Rossum. |
| [Retrieve Document Content](actions/retrieve-document-content.md) | read | Retrieves original document content from Rossum. |
| [Retrieve Download](actions/retrieve-download.md) | read | Retrieves a document download from Rossum. |
| [Retrieve Download Content](actions/retrieve-download-content.md) | read | Retrieves a document download archive from Rossum. |
| [Retrieve Upload](actions/retrieve-upload.md) | read | Retrieves an upload from Rossum. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Queue](actions/delete-queue.md) | delete | Deletes a queue from Rossum. |
| [List Queues](actions/list-queues.md) | read | Retrieves queues from Rossum. |
| [Retrieve Queue](actions/retrieve-queue.md) | read | Retrieves a queue from Rossum. |
| [Update Queue](actions/update-queue.md) | update | Updates a queue in Rossum. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete | Deletes a document from Rossum. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [List Emails](actions/list-emails.md) | read | Retrieves emails from Rossum. |
| [Retrieve Email](actions/retrieve-email.md) | read | Retrieves an email from Rossum. |
| [Retrieve Email Content](actions/retrieve-email-content.md) | read | Retrieves email content from Rossum. |
| [Retrieve Suggested Email Recipients](actions/retrieve-suggested-email-recipients.md) | read | Retrieves suggested email recipients for an annotation in Rossum. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List User Roles](actions/list-user-roles.md) | read | Retrieves user roles from Rossum. |

### Inbox

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inbox](actions/create-inbox.md) | create | Creates a new inbox in Rossum. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Rossum. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Annotation](actions/create-annotation.md) | create | Creates a new annotation in Rossum. |
| [Create Document](actions/create-document.md) | create | Creates a new document in Rossum. |
| [Create Download](actions/create-download.md) | create | Creates a document download in Rossum. |
| [Import Email](actions/import-email.md) | create | Imports an email into Rossum. |

### Queue

| Action | Operation | Description |
| --- | --- | --- |
| [Create Queue](actions/create-queue.md) | create | Creates a new queue in Rossum. |

### Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Create Schema](actions/create-schema.md) | create | Creates a new schema in Rossum. |
| [List Schemas](actions/list-schemas.md) | read | Retrieves schemas from Rossum. |
| [Retrieve Schema](actions/retrieve-schema.md) | read | Retrieves a schema from Rossum. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Label](actions/delete-label.md) | delete | Deletes a label from Rossum. |
| [Update Label](actions/update-label.md) | update | Updates a label in Rossum. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Task](actions/retrieve-task.md) | read | Retrieves a task from Rossum. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Schema](actions/delete-schema.md) | delete | Deletes a schema from Rossum. |
| [Update Schema](actions/update-schema.md) | update | Updates a schema in Rossum. |
| [Validate Schema](actions/validate-schema.md) | read | Validates a schema in Rossum. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Annotation](actions/assign-annotation.md) | update | Assigns assignees to an annotation in Rossum. |
| [Bulk Update Annotation Content](actions/bulk-update-annotation-content.md) | update | Updates annotation content in bulk in Rossum. |
| [Cancel Validation](actions/cancel-validation.md) | update | Cancels validation for an annotation in Rossum. |
| [Confirm Annotation](actions/confirm-annotation.md) | update | Confirms an annotation in Rossum. |
| [Copy Annotation](actions/copy-annotation.md) | update | Copies an annotation to another Rossum queue. |
| [Create Embedded URL](actions/create-embedded-url.md) | create | Creates an embedded URL for an annotation in Rossum. |
| [Delete Inbox](actions/delete-inbox.md) | delete | Deletes an inbox from Rossum. |
| [Export Annotations Cross-Queue](actions/export-annotations-cross-queue.md) | read | Exports annotations across Rossum queues. |
| [Export Queue Annotations](actions/export-queue-annotations.md) | read | Exports annotations from a Rossum queue. |
| [List Annotations](actions/list-annotations.md) | read | Retrieves annotations from Rossum. |
| [List Inboxes](actions/list-inboxes.md) | read | Retrieves inboxes from Rossum. |
| [Postpone Annotation](actions/postpone-annotation.md) | update | Postpones an annotation in Rossum. |
| [Reject Annotation](actions/reject-annotation.md) | update | Rejects an annotation in Rossum. |
| [Retrieve Annotation](actions/retrieve-annotation.md) | read | Retrieves an annotation from Rossum. |
| [Retrieve Annotation Content](actions/retrieve-annotation-content.md) | read | Retrieves annotation content from Rossum. |
| [Retrieve Inbox](actions/retrieve-inbox.md) | read | Retrieves an inbox from Rossum. |
| [Retrieve Related Object Counts](actions/retrieve-related-object-counts.md) | read | Retrieves related object counts for a Rossum queue. |
| [Search Annotations](actions/search-annotations.md) | read | Finds annotations in Rossum using a complex filter. |
| [Start Validation](actions/start-validation.md) | update | Starts validation for an annotation in Rossum. |
| [Update Annotation](actions/update-annotation.md) | update | Updates an annotation in Rossum. |
| [Update Annotation Content](actions/update-annotation-content.md) | update | Updates annotation content in Rossum. |
| [Update Inbox](actions/update-inbox.md) | update | Updates an inbox in Rossum. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Create Upload](actions/create-upload.md) | create | Uploads a document to a Rossum queue. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Rossum. |
| [Retrieve Current User](actions/retrieve-current-user.md) | read | Retrieves the current user from Rossum. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Rossum. |
| [List Users](actions/list-users.md) | read | Retrieves users from Rossum. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from Rossum. |
| [Update User](actions/update-user.md) | update | Updates a user in Rossum. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create | Creates a new workspace in Rossum. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves workspaces from Rossum. |
| [Retrieve Workspace](actions/retrieve-workspace.md) | read | Retrieves a workspace from Rossum. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Workspace](actions/delete-workspace.md) | delete | Deletes a workspace from Rossum. |
| [Update Workspace](actions/update-workspace.md) | update | Updates a workspace in Rossum. |

