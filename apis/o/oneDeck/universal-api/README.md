# <img src="https://images.mindcloud.co/apps/icons/one-deck_1774466427495.png" alt="OneDeck logo" width="28" height="28"> OneDeck: Universal API

Manage OneDeck boards, records, documents, and users

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneDeck/latest
- **Category:** Productivity / Project Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.onedeck.com
- **Vendor API docs:** https://www.onedeck.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneDeck/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Record Attachment](actions/upload-record-attachment.md) | create | Uploads an attachment to a OneDeck board record. |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [List Boards](actions/list-boards.md) | read | Retrieves a list of boards from OneDeck. |

### Board Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Fields](actions/list-board-fields.md) | read | Retrieves fields from a specific OneDeck board. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a document from OneDeck. |
| [List Documents](actions/list-documents.md) | read | Retrieves a list of documents from OneDeck. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create | Creates a new record in a OneDeck board. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a specific OneDeck board. |
| [List Records](actions/list-records.md) | read | Retrieves records from a specific OneDeck board. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in a OneDeck board. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Share Studio User](actions/invite-share-studio-user.md) | create | Invites a user to OneDeck Share Studio. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from OneDeck. |

