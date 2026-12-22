# <img src="https://images.mindcloud.co/apps/icons/notion-logo_1773337117577.png" alt="Notion logo" width="28" height="28"> Notion: Universal API

Write docs, organize projects, manage knowledge, and collaborate with teams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/notion/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.notion.so
- **Vendor API docs:** https://developers.notion.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Bot User](actions/retrieve-bot-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/retrieve-bot-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Data Source](actions/create-data-source.md) | create |  |
| [Update Data Source](actions/update-data-source.md) | update |  |

### Database

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create |  |
| [Update Database](actions/update-database.md) | update |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Append Block Children](actions/append-block-children.md) | update | Appends child blocks to a Notion block. |
| [Complete File Upload](actions/complete-file-upload.md) | update | Finalizes a file upload in Notion. |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Notion. |
| [Create File Upload](actions/create-file-upload.md) | create | Initiates a new file upload in Notion. |
| [Create Page](actions/create-page.md) | create | Creates a new page in Notion. |
| [Delete Block](actions/delete-block.md) | delete | Deletes an existing block from Notion. |
| [List Block Children](actions/list-block-children.md) | read | Retrieves child blocks for a Notion block. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from the connected Notion workspace. |
| [List Data Source Templates](actions/list-data-source-templates.md) | read | Retrieves page templates for a Notion data source. |
| [Query Data Source](actions/query-data-source.md) | read | Retrieves filtered records from a Notion data source. |
| [Retrieve Block](actions/retrieve-block.md) | read | Retrieves details for a block from Notion. |
| [Retrieve Data Source](actions/retrieve-data-source.md) | read | Retrieves a data source from Notion. |
| [Retrieve Data Source Template](actions/retrieve-data-source-template.md) | read | Retrieves a data source template page from Notion. |
| [Retrieve Database (Compatibility)](actions/retrieve-database-compatibility.md) | read | Retrieves a database from Notion's compatibility endpoint. |
| [Retrieve Page](actions/retrieve-page.md) | read | Retrieves details for a page from Notion. |
| [Retrieve Page Property Item](actions/retrieve-page-property-item.md) | read | Retrieves a page property item from Notion. |
| [Search](actions/search.md) | read | Finds pages and data sources in Notion by title. |
| [Send File Upload](actions/send-file-upload.md) | update | Sends file contents to a Notion upload. |
| [Update Block](actions/update-block.md) | update | Updates an existing block in Notion. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Notion. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from the connected Notion workspace. |
| [Retrieve Bot User](actions/retrieve-bot-user.md) | read | Retrieves the current bot user from Notion. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from the connected Notion workspace. |

