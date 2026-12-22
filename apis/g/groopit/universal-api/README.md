# <img src="https://images.mindcloud.co/apps/icons/letsgroopit-logo_1775571471619.jpeg" alt="Groopit logo" width="28" height="28"> Groopit: Universal API

Groopit OData wrapper for assignment and post feeds.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/groopit/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://groopit.co
- **Vendor API docs:** https://groopit.co/help-center/tips-tricks/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Assignments](actions/list-assignments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/groopit/actions/list-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Assignment](actions/get-assignment.md) | read |  |
| [List Assignments](actions/list-assignments.md) | read |  |

### Post

| Action | Operation | Description |
| --- | --- | --- |
| [Get Assignment Post](actions/get-assignment-post.md) | read |  |
| [List Assignment Posts](actions/list-assignment-posts.md) | read |  |

