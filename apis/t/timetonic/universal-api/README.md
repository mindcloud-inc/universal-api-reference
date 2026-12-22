# <img src="https://images.mindcloud.co/apps/icons/id7vcw-mty-logos_1774465063203.jpeg" alt="Timetonic logo" width="28" height="28"> Timetonic: Universal API

Build collaborative business apps, centralize data, and automate workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/timetonic/latest
- **Category:** IT Operations / Database
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://home.timetonic.com
- **Vendor API docs:** https://timetonic.com/live/api/?doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetonic/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Register Application](actions/register-application.md) | create | Creates a new application in Timetonic. |

### Book

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Books Info](actions/get-all-books-info.md) | read | Retrieves information for all books from Timetonic. |
| [Get Book Info](actions/get-book-info.md) | read | Retrieves information for a book from Timetonic. |

### Media File

| Action | Operation | Description |
| --- | --- | --- |
| [Get Images Media Files And Documents From URL](actions/get-images-media-files-and-documents-from-url.md) | read | Retrieves media files and documents from a URL in Timetonic. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Get Book Messages](actions/get-book-messages.md) | read | Retrieves messages for a book from Timetonic. |
| [Send Message](actions/send-message.md) | create | Creates a new message in Timetonic. |

### Oauth Key

| Action | Operation | Description |
| --- | --- | --- |
| [User Login](actions/user-login.md) | create | Creates an OAuth key in Timetonic for user login. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Resumable Upload](actions/resumable-upload.md) | create | Creates a resumable upload in Timetonic. |

### Push Registration

| Action | Operation | Description |
| --- | --- | --- |
| [Register Or Update Push Notification](actions/register-or-update-push-notification.md) | update | Creates or updates a push registration in Timetonic. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session Key](actions/create-session-key.md) | create | Creates a session key in Timetonic. |
| [Get User Session Key](actions/get-user-session-key.md) | read | Retrieves a user session key from Timetonic. |

### Smart Text Field

| Action | Operation | Description |
| --- | --- | --- |
| [Render Smart Text Field](actions/render-smart-text-field.md) | read | Retrieves rendered output for a smart text field from Timetonic. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Get Book Tables](actions/get-book-tables.md) | read | Retrieves tables for a book from Timetonic. |

### Table Row

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Multiple Table Rows](actions/create-or-update-multiple-table-rows.md) | create | Creates or updates multiple table rows in Timetonic. |
| [Create Or Update Table Row](actions/create-or-update-table-row.md) | create | Creates or updates a table row in Timetonic. |
| [Get Table Value Subset](actions/get-table-value-subset.md) | read | Retrieves a subset of table values from Timetonic. |
| [Rollback Change On A Row](actions/rollback-change-on-a-row.md) | update | Rolls back a row change in Timetonic. |

### Table Value Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Table Value Comments](actions/delete-table-value-comments.md) | delete | Deletes comments for a table value from Timetonic. |
| [Edit Table Value Comments](actions/edit-table-value-comments.md) | update | Updates comments for a table value in Timetonic. |
| [Get Table Value Comments](actions/get-table-value-comments.md) | read | Retrieves comments for a table value from Timetonic. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves the current user information from Timetonic. |

