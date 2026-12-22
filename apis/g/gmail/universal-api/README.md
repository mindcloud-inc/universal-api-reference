# <img src="https://images.mindcloud.co/apps/icons/gmail-default-1_1779719609775.png" alt="Google Mail logo" width="28" height="28"> Google Mail: Universal API

Send email, organize inboxes, search messages, and collaborate faster.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gmail/latest
- **Category:** Communication / Email Communications
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mail.google.com/
- **Vendor API docs:** https://developers.google.com/workspace/gmail/api/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Labels](actions/list-labels.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/list-labels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Authenticate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves the current user's Gmail profile. |

### Email Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a Gmail label. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Modify Emails](actions/batch-modify-emails.md) | update | Updates labels on multiple Gmail messages. |
| [Create Draft](actions/create-draft.md) | create | Creates a Gmail draft. |
| [Delete Draft](actions/delete-draft.md) | delete | Deletes a Gmail draft permanently. |
| [Get Draft](actions/get-draft.md) | read | Retrieves a Gmail draft. |
| [Get Email](actions/get-email.md) | read | Retrieves a Gmail message. |
| [Get Email Attachment](actions/get-email-attachment.md) | read | Retrieves a Gmail message attachment. |
| [Get Email Signature](actions/get-email-signature.md) | read | Retrieves a Gmail signature. |
| [Get Filter](actions/get-filter.md) | read | Retrieves a filter from Gmail settings. |
| [Get Thread](actions/get-thread.md) | read | Retrieves a Gmail thread. |
| [Get Vacation Settings](actions/get-vacation-settings.md) | read | Retrieves vacation responder settings from Gmail. |
| [Import Email](actions/import-email.md) | create | Imports a message into Gmail. |
| [Insert Email](actions/insert-email.md) | create | Inserts a message into Gmail. |
| [List Drafts](actions/list-drafts.md) | read | Retrieves drafts from a Gmail mailbox. |
| [List Emails](actions/list-emails.md) | read | Retrieves messages from a Gmail mailbox. |
| [List Filters](actions/list-filters.md) | read | Retrieves filters from Gmail settings. |
| [List Threads](actions/list-threads.md) | read | Retrieves threads from a Gmail mailbox. |
| [Modify Email Labels](actions/modify-email-labels.md) | update | Updates labels on a Gmail message. |
| [Modify Thread Labels](actions/modify-thread-labels.md) | update | Updates labels on a Gmail thread. |
| [Send Draft](actions/send-draft.md) | create | Sends a Gmail draft. |
| [Send Email](actions/send-email.md) | create | Sends a Gmail message. |
| [Start Mailbox Watch (Action)](actions/start-mailbox-watch-action.md) | create | Sets up or updates a Gmail mailbox watch. |
| [Stop Mailbox Watch](actions/stop-mailbox-watch.md) | update | Stops Gmail mailbox push notifications. |
| [Trash Email](actions/trash-email.md) | update | Moves a Gmail message to trash. |
| [Trash Thread](actions/trash-thread.md) | update | Moves a Gmail thread to trash. |
| [Untrash Email](actions/untrash-email.md) | update | Removes a Gmail message from trash. |
| [Untrash Thread](actions/untrash-thread.md) | update | Removes a Gmail thread from trash. |
| [Update Draft](actions/update-draft.md) | update | Updates a Gmail draft. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Label](actions/delete-label.md) | delete | Deletes a Gmail label. |
| [Get Label](actions/get-label.md) | read | Retrieves a Gmail label. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from a Gmail mailbox. |
| [Patch Label](actions/patch-label.md) | update | Updates a Gmail label. |
| [Update Label](actions/update-label.md) | update | Updates a Gmail label. |

