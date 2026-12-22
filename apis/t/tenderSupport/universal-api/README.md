# <img src="https://images.mindcloud.co/apps/icons/tender-support_1775666481743.jpeg" alt="Tender Support logo" width="28" height="28"> Tender Support: Universal API

Tender Support is a support forum and knowledge-base platform. This app connects to Tender's JSON REST API for managing site discussions, users, queues, categories, companies, and knowledge-base content on the configured Tender support site.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tenderSupport/latest
- **Category:** Support / Ticketing
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tenderapp.com
- **Vendor API docs:** https://help.tenderapp.com/kb/api/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Site](actions/get-site.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/get-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Tender Support. |
| [List Categories](actions/list-categories.md) | read | Retrieves support categories from Tender Support. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discussion](actions/get-discussion.md) | read | Retrieves a discussion from Tender Support. |
| [List Discussions](actions/list-discussions.md) | read | Retrieves support discussions from Tender Support. |
| [List Queue Discussions](actions/list-queue-discussions.md) | read | Retrieves discussions from a Tender Support queue. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Article](actions/get-article.md) | read | Retrieves a knowledge base article from Tender Support. |
| [Get Site](actions/get-site.md) | read | Retrieves site details from Tender Support. |
| [List Articles](actions/list-articles.md) | read | Retrieves knowledge base articles from Tender Support. |
| [List Sections](actions/list-sections.md) | read | Retrieves support sections from Tender Support. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Tender Support. |

