# <img src="https://images.mindcloud.co/apps/icons/papyrs_1775567619338.png" alt="Papyrs logo" width="28" height="28"> Papyrs: Universal API

Papyrs is a company intranet and document management platform. This wrapper lets agents list pages, read page content, manage page widgets, search content, access people records, and post to activity feeds from a Papyrs workspace.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/papyrs/latest
- **Category:** Content & Files / Storage
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://papyrs.com/
- **Vendor API docs:** https://papyrs.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Pages](actions/list-pages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papyrs/actions/list-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment Widget](actions/create-attachment-widget.md) | create |  |
| [Delete Attachment Widget](actions/delete-attachment-widget.md) | delete |  |
| [Get Attachment Widget](actions/get-attachment-widget.md) | read |  |
| [Update Attachment Widget](actions/update-attachment-widget.md) | update |  |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Post To Activity Stream](actions/post-to-activity-stream.md) | create |  |
| [Post To Page Discussion](actions/post-to-page-discussion.md) | create |  |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Heading Widget](actions/create-heading-widget.md) | create |  |
| [Create Page](actions/create-page.md) | create |  |
| [Create Text Box Widget](actions/create-text-box-widget.md) | create |  |
| [Delete Heading Widget](actions/delete-heading-widget.md) | delete |  |
| [Delete Page](actions/delete-page.md) | delete |  |
| [Delete Text Box Widget](actions/delete-text-box-widget.md) | delete |  |
| [Get Heading Widget](actions/get-heading-widget.md) | read |  |
| [Get Page](actions/get-page.md) | read |  |
| [Get Text Box Widget](actions/get-text-box-widget.md) | read |  |
| [List Page Records](actions/list-page-records.md) | read |  |
| [List Pages](actions/list-pages.md) | read |  |
| [Update Heading Widget](actions/update-heading-widget.md) | update |  |
| [Update Text Box Widget](actions/update-text-box-widget.md) | update |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Search Results](actions/search-results.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete |  |
| [List People](actions/list-people.md) | read |  |

